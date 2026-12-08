---
title: "Case Study: eBay"
description: "Full system design walkthrough for an eBay-style auction marketplace: auction state machine, proxy bidding, the bid sniper problem, real-time bid updates via WebSocket, and payment escrow. Entry 11 in the progressive series."
parent: case-studies
tags: [system-design, case-studies, interviews, auctions, marketplace]
status: draft
created: 2026-05-21
updated: 2026-05-21
---

eBay combines two genuinely hard problems in one product: a marketplace (catalog, search, payments) and a real-time auction engine (bid placement under contention, proxy bidding, last-second snipes). Most candidates design the marketplace and skip the auction mechanics. That is a mistake. The auction engine is the interesting part: bid placement is a distributed locking problem, proxy bidding is a state machine problem, and the bid sniper problem (sniping all bids in the last 10 seconds) forces a design decision about auction fairness that has no clean technical answer.

## Series concepts

### Introduced here

- **Auction state machine**: PENDING -> ACTIVE -> ENDED, with bid placement only valid in ACTIVE state. Any bid past the end time is rejected. The state machine is the financial source of truth.
- **Proxy bidding**: users submit a maximum bid, not a specific bid amount. The system automatically outbids competitors on their behalf up to their maximum. The runner-up's maximum and the winning bidder's cap determine the displayed price.
- **Bid sniper problem**: legitimate users place bids in the final seconds to deny others the chance to counter-bid. Anti-snipe extension (automatically extend the auction by N minutes if a bid arrives in the last M seconds) is a policy decision, not a technical one.
- **Payment escrow**: buyer pays immediately, funds held until seller ships and buyer confirms receipt. Escrow service sits between payment processor and seller payout.

### Carried forward from prior entries

- **Distributed locking** ([Ticketmaster](../ticketmaster/)): bid placement requires an atomic check-and-update. The same Redis `SET NX PX` lock that reserves a seat now ensures only one bid wins a race condition. Two users bidding at the same millisecond cannot both win.
- **Redis sorted sets** ([News Feed](../facebook-news-feed/), [LeetCode](../leetcode/)): active auctions sorted by end_time. `ZADD auctions:ending {end_timestamp} {auction_id}` enables efficient queries for "which auctions end in the next 10 minutes" -- the hot set that needs real-time bid traffic.
- **WebSocket connection routing** ([WhatsApp](../whatsapp/), [Uber](../uber/)): watchers of an active auction receive real-time bid updates. The same `conn:{user_id} -> gateway_server_id` Redis routing table pushes new bids to all connected watchers.
- **Kafka event pipeline** (all prior entries): every bid placed is published to a Kafka topic for downstream consumers -- analytics, fraud detection, notification service, and bid history storage.
- **ID generation** ([Bitly](../bitly/)): auction IDs, listing IDs, and bid IDs are all Snowflake-style 64-bit integers. Monotonically increasing IDs provide implicit ordering without a separate timestamp sort.
- **Idempotent writes** ([Ad Click Aggregator](../ad-click-aggregator/)): bids carry a client-generated idempotency key. A retry from a dropped network connection cannot create a duplicate bid.

## Clarifying questions

- **Auction types**: English auction (ascending price, highest wins) only, or also Dutch (descending), reserve price, buy-it-now?
- **Auction duration**: fixed end time, or rolling (extend on bid)?
- **Proxy bidding**: does the system auto-bid on the user's behalf, or do users place explicit bids?
- **Payment flow**: buyer pays at auction end, or pay-to-bid model?
- **Scale**: how many active auctions? How many bids per second at peak?
- **Search**: structured product catalog (taxonomy + attributes) or free-text only?

What the answers reveal:
- Buy-it-now + auction on the same listing adds inventory management complexity (must prevent both a bid and a buy-it-now from succeeding simultaneously)
- Auto-extension for anti-snipe changes the bid pipeline (must check time remaining on every bid and conditionally update the end_time)
- Proxy bidding requires storing max_bid per user per auction (sensitive data -- not visible to other users or the seller)

For this walkthrough: English auction, fixed end time (with optional anti-snipe extension), proxy bidding, buyer pays at auction close, 100M active listings, 10M auctions ending per day.

## Estimation

```
Active listings:   100M
Auctions ending:   10M/day = 116/sec
Bids/auction:      avg 30 bids over lifetime, 10 in final 60 seconds
Total bids/day:    10M * 30 = 300M bids/day = 3,472 bid QPS
Peak bid QPS:      auctions cluster at round times (9pm, Sunday)
                   assume 5% of daily auctions end in same hour
                   = 500K auctions/hour * 10 final-minute bids
                   = 5M bids/hour = 1,389 bids/sec peak
                   Burst (last 60s of popular auction): 100 bids/sec per auction

Listing reads:
  20M DAU * 30 page views = 600M reads/day = 6,944 read QPS

Active auction watchers:
  100K concurrent watchers across hot auctions at peak
  Each receives a WebSocket push per new bid
  Peak: 100 bids/sec * avg 50 watchers = 5,000 WebSocket pushes/sec

Storage:
  Listings: 100M * 5 KB (title, description, images metadata) = 500 GB
  Bids: 300M/day * 100 bytes * 365 days = 10.9 TB/year
  Images: avg 8 images/listing * 100M listings * 200 KB = 160 TB (S3)
```

**Concurrency boundary**: bid QPS (3,472 steady, burst to 100/sec per auction) is manageable with a relational DB at the per-auction level, but not with a single global lock. The key is per-auction locking -- each auction's bids are independent, so 10M auctions provide 10M independent lock namespaces.

## High-level design

```mermaid
flowchart TD
    Buyer["Buyer Browser"] -->|"POST /bids"| APIGW["API Gateway"]
    Watcher["Watcher Browser"] <-->|"WebSocket"| WSG["WebSocket Gateway Fleet"]

    APIGW --> BidSvc["Bid Service"]
    BidSvc --> AuctionLock["Redis\nPer-auction lock"]
    BidSvc --> AuctionDB["Auction DB\nPostgreSQL"]
    BidSvc --> KafkaBids["Kafka\nbid-events"]

    KafkaBids --> NotifSvc["Notification\nService"]
    KafkaBids --> BidHistory["Bid History\nCassandra"]
    KafkaBids --> FraudSvc["Fraud\nDetection"]
    KafkaBids --> WatchFanout["Watch Fanout\nService"]

    WatchFanout --> RedisConn["Redis\nconn routing"]
    RedisConn --> WSG

    AuctionDB --> ListingCache["Redis\nListing Cache"]
    ListingCache --> APIGW

    SearchSvc["Search Service\nElasticsearch"] --> APIGW
    AuctionEndSvc["Auction End\nScheduler"] --> AuctionDB
    AuctionEndSvc --> PaymentSvc["Payment /\nEscrow Service"]
```

APIs:

```
POST /auctions
  body:    { listing_id, start_price, reserve_price?, end_time, buy_it_now_price? }
  returns: { auction_id, status: "pending" }

POST /auctions/{id}/bids
  body:    { max_bid: decimal, idempotency_key: uuid }
  returns: { bid_id, current_price, is_winning: bool }
          or 410 if auction has ended

GET /auctions/{id}
  returns: { auction_id, current_price, bid_count, end_time, status,
             time_remaining_seconds, winning_bidder_id }

WebSocket /auctions/{id}/watch
  server pushes: { type: "new_bid", current_price, bid_count, time_remaining_seconds }
                 { type: "auction_ended", winner_id, final_price }
```

## Deep dive: bid placement with distributed lock

Two bids can reach different workers at the same time. A short Redis lease per auction reduces contention. PostgreSQL serializes the committed changes even if the lease expires while a worker is paused.

Within one transaction, lock the auction row before reading or updating its bids. Check for a stored result for this bidder and request key. On a retry, return that result. For a new request, verify the auction is open, validate the submitted maximum, then update the bidder's standing maximum and assign its acceptance sequence under the lock. Keep one standing maximum per bidder.

```sql
SELECT auction_id, end_time, start_price, status
FROM auctions
WHERE auction_id = $1
FOR UPDATE;
```

After recording the new maximum, retrieve the leading two bidders under the same lock. The sequence records when each bidder submitted their current maximum.

```sql
SELECT user_id, max_bid
FROM standing_bids
WHERE auction_id = $1
ORDER BY max_bid DESC, acceptance_sequence ASC
LIMIT 2;
```

Use the pricing rule below, then persist the winner, displayed price, result for this request key, and an outbox event in the transaction. A losing bid can still raise the displayed price. Release the Redis lease only if the worker still owns it. A separate publisher forwards committed events to Kafka.

The transaction helper below locks the auction row before invoking its callback. The lease helper releases only a matching owner token. Each database operation inside the callback uses that same transaction.

```python
def place_bid(auction_id, bidder_id, maximum, request_key):
    with auction_lease(auction_id), db.locked_auction(auction_id) as tx:
        previous = tx.result_for(bidder_id, request_key)
        if previous is not None:
            return previous
        tx.validate_and_record_maximum(bidder_id, maximum)
        winner, price = tx.resolve_proxy_price()
        return tx.record_result_and_outbox(bidder_id, request_key, winner, price)
```

```typescript
async function placeBid(auctionId: string, bidderId: string, maxCents: number, key: string) {
  return withAuctionLease(auctionId, () => db.withLockedAuction(auctionId, async tx => {
    const previous = await tx.resultFor(bidderId, key);
    if (previous) return previous;
    await tx.validateAndRecordMaximum(bidderId, maxCents);
    const { winner, price } = await tx.resolveProxyPrice();
    return tx.recordResultAndOutbox(bidderId, key, winner, price);
  }));
}
```

```go
func placeBid(ctx context.Context, auctionID, bidderID string, maxCents int64, key string) (*BidResult, error) {
    release, err := acquireAuctionLease(ctx, auctionID)
    if err != nil {
        return nil, err
    }
    defer release()
    return db.WithLockedAuction(ctx, auctionID, func(tx AuctionTx) (*BidResult, error) {
        previous, err := tx.ResultFor(bidderID, key)
        if err != nil || previous != nil {
            return previous, err
        }
        if err := tx.ValidateAndRecordMaximum(bidderID, maxCents); err != nil {
            return nil, err
        }
        winner, price, err := tx.ResolveProxyPrice()
        if err != nil {
            return nil, err
        }
        return tx.RecordResultAndOutbox(bidderID, key, winner, price)
    })
}
```

## Deep dive: proxy bidding

Proxy bidding (eBay's "automatic bidding") means the user states their maximum willingness to pay, and the system bids on their behalf. The first bidder leads at the starting price. With two or more bidders, take the runner-up's maximum plus the increment and cap the result at the leader's maximum. The earliest accepted maximum wins a tie. The examples below use the two rows in the query's order.

```python
BID_INCREMENTS = [
    (1.00,   0.05),
    (5.00,   0.25),
    (25.00,  0.50),
    (100.00, 1.00),
    (250.00, 2.50),
    (500.00, 5.00),
    (1000.00, 10.00),
    (2500.00, 25.00),
    (float("inf"), 50.00),
]

def get_bid_increment(current_price: float) -> float:
    for threshold, increment in BID_INCREMENTS:
        if current_price < threshold:
            return increment
    return 50.00

def resolve_proxy_bids(auction_id: str):
    """Re-resolve after any bid to set correct current price."""
    top_two = db.get_top_two_max_bids(auction_id)
    if len(top_two) < 2:
        price = db.get_start_price(auction_id)
        if top_two:
            db.set_current_price(auction_id, price, winner=top_two[0]["user_id"])
        return price

    winner_max = top_two[0]["max_bid"]
    second_max = top_two[1]["max_bid"]
    increment = get_bid_increment(second_max)
    current_price = min(winner_max, second_max + increment)
    db.set_current_price(auction_id, current_price, winner=top_two[0]["user_id"])
    return current_price
```

```typescript
const BID_INCREMENTS: [number, number][] = [
  [1.00,     0.05],
  [5.00,     0.25],
  [25.00,    0.50],
  [100.00,   1.00],
  [250.00,   2.50],
  [500.00,   5.00],
  [1000.00,  10.00],
  [2500.00,  25.00],
  [Infinity, 50.00],
];

function getBidIncrement(currentPrice: number): number {
  for (const [threshold, increment] of BID_INCREMENTS) {
    if (currentPrice < threshold) return increment;
  }
  return 50.00;
}

interface MaxBidRow {
  user_id: string;
  max_bid: number;
}

async function resolveProxyBids(auctionId: string): Promise<number> {
  // Re-resolve after any bid to set correct current price
  const topTwo: MaxBidRow[] = await db.getTopTwoMaxBids(auctionId);
  if (topTwo.length < 2) {
    const price = await db.getStartPrice(auctionId);
    if (topTwo.length) await db.setCurrentPrice(auctionId, price, topTwo[0].user_id);
    return price;
  }

  const winnerMax = topTwo[0].max_bid;
  const secondMax = topTwo[1].max_bid;
  const increment = getBidIncrement(secondMax);
  const currentPrice = Math.min(winnerMax, secondMax + increment);
  await db.setCurrentPrice(auctionId, currentPrice, topTwo[0].user_id);
  return currentPrice;
}
```

```go
package main

import (
	"context"
	"math"
)

var bidIncrements = [][2]float64{
	{1.00,     0.05},
	{5.00,     0.25},
	{25.00,    0.50},
	{100.00,   1.00},
	{250.00,   2.50},
	{500.00,   5.00},
	{1000.00,  10.00},
	{2500.00,  25.00},
	{math.Inf(1), 50.00},
}

func getBidIncrement(currentPrice float64) float64 {
	for _, pair := range bidIncrements {
		if currentPrice < pair[0] {
			return pair[1]
		}
	}
	return 50.00
}

type MaxBidRow struct {
	UserID string
	MaxBid float64
}

// resolveProxyBids re-resolves after any bid to set the correct current price.
func resolveProxyBids(ctx context.Context, auctionID string) (float64, error) {
	topTwo, err := db.GetTopTwoMaxBids(ctx, auctionID)
	if err != nil {
		return 0, err
	}
	if len(topTwo) < 2 {
		price, err := db.GetStartPrice(ctx, auctionID)
		if err == nil && len(topTwo) == 1 {
			err = db.SetCurrentPrice(ctx, auctionID, price, topTwo[0].UserID)
		}
		return price, err
	}

	winnerMax := topTwo[0].MaxBid
	secondMax := topTwo[1].MaxBid
	increment := getBidIncrement(secondMax)
	currentPrice := math.Min(winnerMax, secondMax+increment)
	if err := db.SetCurrentPrice(ctx, auctionID, currentPrice, topTwo[0].UserID); err != nil {
		return 0, err
	}
	return currentPrice, nil
}
```

Suppose the runner-up offers $40 and the increment is $1. A leader willing to pay $45 leads at $41. A leader capped at $40.50 leads at $40.50. If both bidders offer $40, the earlier one leads at $40. Buyers see the displayed price while the service keeps the submitted maxima private.

## Deep dive: real-time bid updates

Watchers of an active auction receive live bid updates via WebSocket. The connection routing table from [WhatsApp](../whatsapp/) and [Uber](../uber/) is reused directly:

```python
def publish_bid_event(auction_id: str, bid_id: str, new_price: float):
    event = {
        "type": "new_bid",
        "auction_id": auction_id,
        "bid_id": bid_id,
        "current_price": new_price,
        "bid_count": db.get_bid_count(auction_id),
        "time_remaining_seconds": db.get_time_remaining(auction_id),
    }
    # Publish to Kafka for durability and fan-out
    kafka.produce("bid-events", key=auction_id, value=json.dumps(event))

# Watch fanout consumer
def handle_bid_event(event: dict):
    auction_id = event["auction_id"]
    watchers = db.get_auction_watchers(auction_id)  # users who have this auction open
    for user_id in watchers:
        gateway_id = r.get(f"conn:{user_id}")
        if gateway_id:
            r.publish(f"gateway:{gateway_id}", json.dumps({
                "user_id": user_id,
                "payload": event,
            }))
        # Offline watchers get a push notification via notification service
```

```typescript
import { Kafka } from 'kafkajs';
import { createClient } from 'redis';

const kafka = new Kafka({ brokers: ['kafka:9092'] });
const producer = kafka.producer();
await producer.connect();

const redis = createClient({ url: 'redis://redis-conn:6379' });
await redis.connect();

interface BidEvent {
  type: 'new_bid';
  auction_id: string;
  bid_id: string;
  current_price: number;
  bid_count: number;
  time_remaining_seconds: number;
}

async function publishBidEvent(auctionId: string, bidId: string, newPrice: number): Promise<void> {
  const event: BidEvent = {
    type: 'new_bid',
    auction_id: auctionId,
    bid_id: bidId,
    current_price: newPrice,
    bid_count: await db.getBidCount(auctionId),
    time_remaining_seconds: await db.getTimeRemaining(auctionId),
  };
  // Publish to Kafka for durability and fan-out
  await producer.send({
    topic: 'bid-events',
    messages: [{ key: auctionId, value: JSON.stringify(event) }],
  });
}

// Watch fanout consumer
async function handleBidEvent(event: BidEvent): Promise<void> {
  const watchers = await db.getAuctionWatchers(event.auction_id); // users who have this auction open
  for (const userId of watchers) {
    const gatewayId = await redis.get(`conn:${userId}`);
    if (gatewayId) {
      await redis.publish(`gateway:${gatewayId}`, JSON.stringify({
        user_id: userId,
        payload: event,
      }));
    }
    // Offline watchers get a push notification via notification service
  }
}
```

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"

	"github.com/segmentio/kafka-go"
)

type BidEvent struct {
	Type                 string  `json:"type"`
	AuctionID            string  `json:"auction_id"`
	BidID                string  `json:"bid_id"`
	CurrentPrice         float64 `json:"current_price"`
	BidCount             int     `json:"bid_count"`
	TimeRemainingSeconds int64   `json:"time_remaining_seconds"`
}

func publishBidEvent(ctx context.Context, auctionID, bidID string, newPrice float64) error {
	bidCount, _ := db.GetBidCount(ctx, auctionID)
	timeRemaining, _ := db.GetTimeRemaining(ctx, auctionID)
	event := BidEvent{
		Type:                 "new_bid",
		AuctionID:            auctionID,
		BidID:                bidID,
		CurrentPrice:         newPrice,
		BidCount:             bidCount,
		TimeRemainingSeconds: timeRemaining,
	}
	data, err := json.Marshal(event)
	if err != nil {
		return err
	}
	// Publish to Kafka for durability and fan-out
	w := kafka.NewWriter(kafka.WriterConfig{
		Brokers: []string{"kafka:9092"},
		Topic:   "bid-events",
	})
	defer w.Close()
	return w.WriteMessages(ctx, kafka.Message{Key: []byte(auctionID), Value: data})
}

// handleBidEvent is the watch fanout consumer.
func handleBidEvent(ctx context.Context, event BidEvent) error {
	watchers, err := db.GetAuctionWatchers(ctx, event.AuctionID) // users who have this auction open
	if err != nil {
		return err
	}
	payload, _ := json.Marshal(event)
	for _, userID := range watchers {
		gatewayID, err := rdb.Get(ctx, fmt.Sprintf("conn:%s", userID)).Result()
		if err == nil && gatewayID != "" {
			msg, _ := json.Marshal(map[string]interface{}{
				"user_id": userID,
				"payload": json.RawMessage(payload),
			})
			rdb.Publish(ctx, fmt.Sprintf("gateway:%s", gatewayID), string(msg))
		}
		// Offline watchers get a push notification via notification service
	}
	return nil
}
```

Auction watcher lists are stored in Redis as a set: `SADD watchers:{auction_id} {user_id}` on WebSocket connect, `SREM` on disconnect. TTL = auction end time. For a popular auction with 10,000 watchers and 100 bids/sec in the final minute, that is 1M Redis publishes/sec peak for that one auction. Mitigate with broadcast to a pub/sub channel instead of per-user publishes:

```python
# Instead of per-user publish, publish once to auction channel
r.publish(f"auction:{auction_id}:bids", json.dumps(event))

# Gateway servers subscribe to all auctions their connected users are watching
# On receiving a channel message, fan out to all local WebSocket connections watching that auction
```

```typescript
// Instead of per-user publish, publish once to auction channel
await redis.publish(`auction:${auctionId}:bids`, JSON.stringify(event));

// Gateway servers subscribe to all auctions their connected users are watching
// On receiving a channel message, fan out to all local WebSocket connections watching that auction
```

```go
// Instead of per-user publish, publish once to auction channel
rdb.Publish(ctx, fmt.Sprintf("auction:%s:bids", auctionID), string(payload))

// Gateway servers subscribe to all auctions their connected users are watching
// On receiving a channel message, fan out to all local WebSocket connections watching that auction
```

## Deep dive: auction end and payment

When an auction ends, the Auction End Scheduler picks it up (polls `ZRANGEBYSCORE auctions:ending 0 {now}` every 10 seconds) and triggers the close flow:

```python
def close_auction(auction_id: str):
    with db.transaction():
        auction = db.lock_and_get(auction_id)
        if auction["status"] != "ACTIVE":
            return  # idempotent: already closed

        winner = db.get_winning_bidder(auction_id)
        final_price = auction["current_price"]

        if winner and final_price >= auction.get("reserve_price", 0):
            db.update_auction(auction_id, status="ENDED", winner_id=winner, final_price=final_price)
            payment_service.create_escrow(
                buyer_id=winner,
                seller_id=auction["seller_id"],
                amount=final_price,
                auction_id=auction_id,
            )
            kafka.produce("auction-ended", { "auction_id": auction_id, "winner": winner, "price": final_price })
        else:
            db.update_auction(auction_id, status="ENDED_NO_SALE")

        r.zrem("auctions:ending", auction_id)
```

```typescript
import { Kafka } from 'kafkajs';
import { createClient } from 'redis';

const kafka = new Kafka({ brokers: ['kafka:9092'] });
const producer = kafka.producer();
await producer.connect();

const redis = createClient({ url: 'redis://redis-auctions:6379' });
await redis.connect();

async function closeAuction(auctionId: string): Promise<void> {
  await db.transaction(async (tx) => {
    const auction = await tx.lockAndGet(auctionId);
    if (auction.status !== 'ACTIVE') {
      return; // idempotent: already closed
    }

    const winner = await tx.getWinningBidder(auctionId);
    const finalPrice = auction.current_price;

    if (winner && finalPrice >= (auction.reserve_price ?? 0)) {
      await tx.updateAuction(auctionId, { status: 'ENDED', winner_id: winner, final_price: finalPrice });
      await paymentService.createEscrow({
        buyer_id: winner,
        seller_id: auction.seller_id,
        amount: finalPrice,
        auction_id: auctionId,
      });
      await producer.send({
        topic: 'auction-ended',
        messages: [{ key: auctionId, value: JSON.stringify({ auction_id: auctionId, winner, price: finalPrice }) }],
      });
    } else {
      await tx.updateAuction(auctionId, { status: 'ENDED_NO_SALE' });
    }

    await redis.zRem('auctions:ending', auctionId);
  });
}
```

```go
package main

import (
	"context"
	"encoding/json"

	"github.com/segmentio/kafka-go"
)

func closeAuction(ctx context.Context, auctionID string) error {
	return db.Transaction(ctx, func(ctx context.Context, tx DB) error {
		auction, err := tx.LockAndGet(ctx, auctionID)
		if err != nil {
			return err
		}
		if auction.Status != "ACTIVE" {
			return nil // idempotent: already closed
		}

		winner, err := tx.GetWinningBidder(ctx, auctionID)
		if err != nil {
			return err
		}
		finalPrice := auction.CurrentPrice

		if winner != "" && finalPrice >= auction.ReservePrice {
			if err := tx.UpdateAuction(ctx, auctionID, AuctionUpdate{
				Status:     "ENDED",
				WinnerID:   winner,
				FinalPrice: finalPrice,
			}); err != nil {
				return err
			}
			if err := paymentService.CreateEscrow(ctx, EscrowRequest{
				BuyerID:   winner,
				SellerID:  auction.SellerID,
				Amount:    finalPrice,
				AuctionID: auctionID,
			}); err != nil {
				return err
			}
			msg, _ := json.Marshal(map[string]interface{}{
				"auction_id": auctionID,
				"winner":     winner,
				"price":      finalPrice,
			})
			w := kafka.NewWriter(kafka.WriterConfig{Brokers: []string{"kafka:9092"}, Topic: "auction-ended"})
			defer w.Close()
			w.WriteMessages(ctx, kafka.Message{Key: []byte(auctionID), Value: msg})
		} else {
			if err := tx.UpdateAuction(ctx, auctionID, AuctionUpdate{Status: "ENDED_NO_SALE"}); err != nil {
				return err
			}
		}

		rdb.ZRem(ctx, "auctions:ending", auctionID)
		return nil
	})
}
```

The payment escrow flow: buyer is charged immediately. Funds are held by eBay. When the seller marks the item as shipped and the buyer confirms receipt (or a 14-day window expires), eBay releases funds to the seller. Disputes pause the release and route to customer support.

The escrow payment is idempotent: `create_escrow` uses `auction_id` as an idempotency key. Retries from crashes do not double-charge.

## Failure modes

**Bid service crash mid-auction**: the per-auction Redis lock has a 10-second TTL. If the bid service crashes while holding the lock, the lock expires and the next bid request acquires it. The interrupted bid may have partially written -- check for the idempotency key on recovery. If found, return the existing result. If not, the bid was never committed and the user should retry.

**Auction End Scheduler failure**: auctions past their end time remain in ACTIVE state. A watchdog alerts if any auction in `auctions:ending` has an end_time more than 60 seconds in the past without transitioning to ENDED. On recovery, the scheduler processes the backlog in end_time order. Late closure adds minutes of extra bidding time -- acceptable as a degraded mode.

**Redis connection routing table failure**: bid watchers do not receive real-time updates. They fall back to polling `GET /auctions/{id}` every 5 seconds. Bids are still accepted and recorded. The auction continues correctly -- only real-time delivery is degraded.

**Payment escrow service unavailable**: auction closes, winner is recorded in the DB, but escrow creation fails. A Kafka consumer retries the `create_escrow` call with exponential backoff. The idempotency key prevents double-charging when the service recovers.

**Fraudulent bid**: a user places a high bid and then never pays. Fraud detection (downstream Kafka consumer, ML model on bid velocity, account age, payment history) flags the bid. Post-auction: unpaid item process, negative feedback, account suspension. Pre-auction: require verified payment method before allowing bids above a threshold.

## Key takeaways

**Per-auction locking, not global locking, is the key insight.** A global lock for all bids would serialize every bid across every auction -- catastrophic at 3,472 bids/sec. Scoping the lock to `auction:{auction_id}` gives 10M independent lock namespaces. Contention only occurs within one auction, and only during the final high-activity minutes.

**Proxy bidding requires storing max bids as a secret.** The displayed current price is derived from the top two max bids -- but the max bids themselves are private. This means two separate values per user per auction: their max_bid (private) and the derived current_price (public). Never return max_bid in any API response to a user other than the owner.

**The bid sniper problem has no clean technical fix.** Anti-snipe extension (auto-extend on late bid) is a business policy, not a technical solution. This example lets the seller choose an extension policy. The design must make the policy configurable at the auction level, not hardcoded.

**The WebSocket fan-out pattern from WhatsApp and Uber is identical here.** The conn routing table, Redis pub/sub, and gateway architecture are the same. Recognizing this in an interview -- "this is the same real-time delivery layer we designed for the chat system" -- demonstrates pattern recognition across systems.

**Payment escrow needs its own idempotency layer.** The auction close flow spans multiple services (auction DB, payment service, notification). Any step can fail. The entire flow must be retryable with idempotent operations at each step. This is the saga pattern applied to the payment flow.

## References

- [Designing Data-Intensive Applications, Kleppmann, Chapter 9 (consistency and consensus)](https://dataintensive.net/)
- [Redis distributed locking (Redlock)](https://redis.io/docs/manual/patterns/distributed-locks/)
- [Saga pattern, microservices.io](https://microservices.io/patterns/data/saga.html)

## Related topics

- [Interview Framework](../../interview-framework/), the 4-step approach used in this walkthrough
- [Distributed Locking](../../distributed-locking/), the Redis lock primitives used for bid placement
- [Message Queues](../../message-queues/), Kafka bid event pipeline
- [Ticketmaster](../ticketmaster/), the same distributed lock pattern for seat reservation
- [WhatsApp](../whatsapp/), the same WebSocket routing table for real-time bid delivery
- [Ad Click Aggregator](../ad-click-aggregator/), idempotent event recording
- [Saga Pattern](../../saga-pattern/), the payment escrow close flow
