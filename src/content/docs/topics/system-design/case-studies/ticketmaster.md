---
title: "Case Study: Ticketmaster"
description: "Full system design walkthrough for Ticketmaster: distributed seat reservation with Redis locks, flash sale queue design to absorb thundering herds, optimistic vs pessimistic locking tradeoffs, and idempotent booking."
parent: case-studies
tags: [system-design, case-studies, interviews]
status: draft
created: 2026-05-21
updated: 2026-05-21
---

When a Taylor Swift sale opens, 5 million users may compete for 70,000 seats. A naive "check then reserve" sequence creates a race condition that oversells inventory. The queue absorbs the opening spike. A database transaction assigns every seat in a booking to the same buyer or leaves all existing seat assignments unchanged.

## Series concepts

### Introduced here

- **Seat ownership**: a Redis admission key reduces competing attempts. PostgreSQL records the buyer’s booking and its seat holds together.
- **Flash sale queue (thundering herd mitigation):** route all incoming requests through a Kafka topic at sale open. Workers process sequentially. Users who cannot be served immediately receive a queue position and estimated wait time. The queue limits the rate at which booking attempts reach the database.
- **Seat row locking**: locking requested seats in a consistent order lets each booking check availability before any of its holds become visible.

### Carried forward from prior entries

- **Redis ([Bitly](../bitly/)):** caches seat availability and filters competing reservation attempts.
- **Kafka ([Bitly](../bitly/), [Dropbox](../dropbox/)):** booking events and the flash sale request queue both route through Kafka.
- **ID generation ([Bitly](../bitly/)):** booking IDs generated via Snowflake-style service.

## Clarifying questions

Ask these before drawing anything:

- **Scale**: how many events? How many seats per event? What is the peak concurrent user load at a major sale?
- **Seat selection**: do users choose specific seats, or are they assigned?
- **Hold duration**: how long can a user hold a seat before payment times out?
- **Waitlist**: if a sale sells out, is there a waitlist for cancellations?
- **Resale**: does the platform support fan-to-fan resale?
- **Geography**: is this global or regional?

What the answers reveal:

- Specific seat selection (vs general admission) means the lock granularity is per seat, not per event
- Hold duration drives the Redis key TTL and the timeout window in the booking flow
- Waitlist adds a secondary queue that activates on lock expiry
- Resale means inventory can return to the pool after initial sellout

For this walkthrough: 500M users, 100K events/day, users choose specific seats, 10-minute hold, waitlist supported, global deployment.

## Estimation

```
Peak event scenario (Taylor Swift):
  70,000 seats
  5,000,000 concurrent users at sale open (10 AM sharp)
  Requests in first 60 seconds: ~5M
  Write QPS at sale open: 5M / 60 = ~83,000 requests/sec

Steady-state:
  100K events/day
  Average 5,000 seats/event = 500M seat transactions/day
  500M / 86,400 = ~5,787 bookings/sec average

Seat map reads (much heavier):
  Users browse seat maps before purchasing
  Read/write ratio: ~100:1 for seat availability queries
  Read QPS at peak: ~8M reads/sec (for major event)

Storage:
  Events: 100K/day * 365 * 5 = 182.5M events
  Seats: avg 5,000/event = 912.5B seat records
  Per seat record: ~200 bytes
  Total: ~182 TB (need sharding and archival)
```

**Capacity driver**: the peak write QPS (83K/sec) during flash sale opens is the dominant design constraint. The system must absorb this spike without overselling inventory or degrading response time below 5 seconds.

## High-level design

```mermaid
flowchart TD
    User -->|browse events| CDN[CDN / Edge Cache]
    CDN -->|miss| EventSvc[Event Service]
    EventSvc --> EventDB[(Event DB\nPostgreSQL)]

    User -->|select seat| SeatSvc[Seat Service]
    SeatSvc --> Redis[(Redis\nSeat Cache + Locks)]

    User -->|sale open request| Queue[Request Queue\nKafka: sale.requests]
    Queue --> Worker[Booking Worker]
    Worker -->|SET NX PX 600000| Redis
    Worker -->|write booking| BookingDB[(Booking DB\nPostgreSQL)]
    Worker -->|notify user| WS[WebSocket / Push]

    BookingDB -->|on payment success| PaymentSvc[Payment Service]
    PaymentSvc -->|confirm held seats in transaction| BookingDB
    PaymentSvc -->|refresh seat cache| Redis
    PaymentSvc --> Kafka2[Kafka: booking.confirmed]
```

Core endpoints:

```
GET /events/{event_id}/seats
  returns: seat map with availability status per seat

POST /bookings/reserve
  body:    { event_id, seat_ids: string[], idempotency_key: string }
  returns: { booking_id, held_until: timestamp, payment_url }

POST /bookings/{booking_id}/confirm
  body:    { payment_token }
  returns: { booking_id, confirmation_code, tickets: [...] }

DELETE /bookings/{booking_id}
  (release hold voluntarily, or called by timeout worker)
```

## Deep dive: seat reservation with distributed lock

The race condition happens here. Two users select the same seat at the same millisecond. Without a lock, both see "available" in the database, both attempt to book, and both succeed -- overselling the seat.

The initial admission check uses Redis `SET key value NX PX milliseconds`: atomic, sets the key only if it does not exist (NX), expires after the hold window (PX).

```python
import redis
import uuid

r = redis.Redis(host='redis-cluster', port=6379)

HOLD_DURATION_MS = 10 * 60 * 1000  # 10 minutes

def try_reserve_seat(seat_id: str, user_id: str) -> bool:
    """
    Returns True if the seat was successfully locked for this user.
    Returns False if another user already holds it.
    """
    key = f"seat:lock:{seat_id}"
    acquired = r.set(key, user_id, nx=True, px=HOLD_DURATION_MS)
    return acquired is not None

def release_seat(seat_id: str, user_id: str) -> bool:
    """
    Release the lock only if this user holds it (Lua script for atomicity).
    """
    lua_script = """
    if redis.call("GET", KEYS[1]) == ARGV[1] then
        return redis.call("DEL", KEYS[1])
    else
        return 0
    end
    """
    result = r.eval(lua_script, 1, f"seat:lock:{seat_id}", user_id)
    return result == 1

```

```typescript
import { createClient } from 'redis';

const client = createClient({ url: 'redis://redis-cluster:6379' });
await client.connect();

const HOLD_DURATION_MS = 10 * 60 * 1000; // 10 minutes

async function tryReserveSeat(seatId: string, userId: string): Promise<boolean> {
  // SET key value NX PX milliseconds -- atomic, sets only if key does not exist
  const result = await client.set(`seat:lock:${seatId}`, userId, {
    NX: true,
    PX: HOLD_DURATION_MS,
  });
  return result !== null;
}

async function releaseSeat(seatId: string, userId: string): Promise<boolean> {
  // Lua script: release only if this user holds the lock
  const luaScript = `
    if redis.call("GET", KEYS[1]) == ARGV[1] then
      return redis.call("DEL", KEYS[1])
    else
      return 0
    end
  `;
  const result = await client.eval(luaScript, {
    keys: [`seat:lock:${seatId}`],
    arguments: [userId],
  });
  return result === 1;
}

```

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

var rdb = redis.NewClient(&redis.Options{Addr: "redis-cluster:6379"})

const holdDuration = 10 * time.Minute

func tryReserveSeat(ctx context.Context, seatID, userID string) (bool, error) {
	// SET key value NX PX -- atomic, sets only if key does not exist
	result, err := rdb.SetNX(ctx, fmt.Sprintf("seat:lock:%s", seatID), userID, holdDuration).Result()
	if err != nil {
		return false, err
	}
	return result, nil
}

// luaRelease releases the lock only if the caller is the lock holder.
var luaRelease = redis.NewScript(`
	if redis.call("GET", KEYS[1]) == ARGV[1] then
		return redis.call("DEL", KEYS[1])
	else
		return 0
	end
`)

func releaseSeat(ctx context.Context, seatID, userID string) (bool, error) {
	result, err := luaRelease.Run(ctx, rdb, []string{fmt.Sprintf("seat:lock:%s", seatID)}, userID).Int()
	if err != nil {
		return false, err
	}
	return result == 1, nil
}

```

The Lua script for release is critical: it checks that the caller is the lock holder before deleting. Without this check, a slow payment process could expire the lock, a second user could acquire it, and then the first user's delayed release would evict the second user's lock.

### Confirm against the seat owner in PostgreSQL

The booking worker creates a pending booking and records its requested seats in the same transaction. It locks the seat rows in seat ID order and claims each available seat or expired hold by storing the booking ID and expiry. A sold seat or a live hold owned by another booking aborts the whole transaction. Only after commit does the worker send a payment link. Redis can shed contending requests while a hold is live.

At checkout, lock the pending booking for the authenticated user, then lock its requested seats in the same order. An already confirmed booking returns its existing tickets. For a pending booking, use the seat IDs recorded on that booking and run this update inside the transaction. Here `$1` is the booking ID and `$2` is its stored seat ID array.

```sql
UPDATE seats
SET status = 'sold'
WHERE seat_id = ANY ($2)
  AND status = 'held'
  AND booking_id = $1
  AND held_until > clock_timestamp()
RETURNING seat_id;
```

Compare the returned seats with the complete requested set. A mismatch rolls back all seat changes. On a match, mark the booking confirmed and commit before updating the cache. If payment was authorized and the hold has expired, void the authorization. A delayed payment callback cannot sell seats that now belong to another booking.

## Deep dive: flash sale queue

At 10:00:00 AM, 5 million requests arrive simultaneously. The seat service cannot handle 83,000 writes/sec. Without a queue, two outcomes are both bad: the service crashes (5M users get errors), or the database is overwhelmed (slow responses, potential oversell under load).

The correct pattern: treat the incoming spike as a Kafka topic. Workers drain the queue at a rate the database and Redis can sustain. Users get a queue position immediately. Workers drain each partition in order.

```python
from kafka import KafkaProducer, KafkaConsumer
import json
import time

producer = KafkaProducer(
    bootstrap_servers=['kafka-1:9092'],
    value_serializer=lambda v: json.dumps(v).encode()
)

def enqueue_reservation_request(user_id: str, event_id: str, seat_ids: list[str]) -> str:
    """
    Accept the request immediately and return a queue position.
    The actual reservation happens asynchronously.
    """
    request_id = generate_snowflake_id()
    queue_position = get_queue_depth(event_id) + 1

    producer.send('sale.requests', {
        'request_id': request_id,
        'user_id': user_id,
        'event_id': event_id,
        'seat_ids': seat_ids,
        'enqueued_at': time.time(),
    })

    # store queue position in Redis for polling
    r.setex(f"queue:position:{request_id}", 3600, queue_position)

    return request_id

# Worker: drains the queue at a controlled rate
consumer = KafkaConsumer('sale.requests', group_id='booking-workers', enable_auto_commit=False)

for msg in consumer:
    req = json.loads(msg.value)
    booking = reserve_in_postgres(req)
    notify_user(req['user_id'], booking['status'], booking)
    consumer.commit()
```

```typescript
import { Kafka } from 'kafkajs';
import { createClient } from 'redis';

interface SaleRequest {
  requestId: string;
  userId: string;
  eventId: string;
  seatIds: string[];
  enqueuedAt: number;
}

const kafka = new Kafka({ brokers: ['kafka-1:9092'] });
const producer = kafka.producer();
await producer.connect();

const redisClient = createClient({ url: 'redis://redis-cluster:6379' });
await redisClient.connect();

async function enqueueReservationRequest(
  userId: string,
  eventId: string,
  seatIds: string[],
): Promise<string> {
  const requestId = generateSnowflakeId();
  const queuePosition = (await getQueueDepth(eventId)) + 1;

  await producer.send({
    topic: 'sale.requests',
    messages: [{
      value: JSON.stringify({
        requestId,
        userId,
        eventId,
        seatIds,
        enqueuedAt: Date.now() / 1000,
      } satisfies SaleRequest),
    }],
  });

  // store queue position in Redis for polling
  await redisClient.setEx(`queue:position:${requestId}`, 3600, String(queuePosition));

  return requestId;
}

// Worker: drains the queue at a controlled rate
async function startBookingWorker(): Promise<void> {
  const consumer = kafka.consumer({ groupId: 'booking-workers' });
  await consumer.connect();
  await consumer.subscribe({ topic: 'sale.requests' });

  await consumer.run({
    eachMessage: async ({ message }) => {
      const req: SaleRequest = JSON.parse(message.value!.toString());
      const booking = await reserveInPostgres(req);
      await notifyUser(req.userId, booking.status, booking);
    },
  });
}
```

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"

	"github.com/redis/go-redis/v9"
	"github.com/segmentio/kafka-go"
)

type SaleRequest struct {
	RequestID  string   `json:"request_id"`
	UserID     string   `json:"user_id"`
	EventID    string   `json:"event_id"`
	SeatIDs    []string `json:"seat_ids"`
	EnqueuedAt float64  `json:"enqueued_at"`
}

var saleWriter = &kafka.Writer{
	Addr:  kafka.TCP("kafka-1:9092"),
	Topic: "sale.requests",
}

func enqueueReservationRequest(ctx context.Context, userID, eventID string, seatIDs []string) (string, error) {
	requestID := generateSnowflakeID()
	queuePosition, err := getQueueDepth(ctx, eventID)
	if err != nil {
		return "", err
	}

	req := SaleRequest{
		RequestID:  requestID,
		UserID:     userID,
		EventID:    eventID,
		SeatIDs:    seatIDs,
		EnqueuedAt: float64(time.Now().UnixMilli()) / 1000,
	}
	payload, _ := json.Marshal(req)
	if err := saleWriter.WriteMessages(ctx, kafka.Message{Value: payload}); err != nil {
		return "", err
	}

	// store queue position in Redis for polling
	rdb.SetEx(ctx, fmt.Sprintf("queue:position:%s", requestID), fmt.Sprintf("%d", queuePosition+1), time.Hour)

	return requestID, nil
}

// startBookingWorker drains the queue at a controlled rate.
func startBookingWorker(ctx context.Context) {
	reader := kafka.NewReader(kafka.ReaderConfig{
		Brokers: []string{"kafka-1:9092"},
		Topic:   "sale.requests",
		GroupID: "booking-workers",
	})
	defer reader.Close()

	for {
		m, err := reader.FetchMessage(ctx)
		if err != nil {
			log.Printf("worker read error: %v", err)
			break
		}
		var req SaleRequest
		if err := json.Unmarshal(m.Value, &req); err != nil {
			continue
		}

		booking, err := reserveInPostgres(ctx, req)
		if err != nil {
			log.Printf("reservation failed: %v", err)
			return
		}
		notifyUser(ctx, req.UserID, booking.Status, booking)
		if err := reader.CommitMessages(ctx, m); err != nil {
			return
		}
	}
}
```

Each worker calls the reservation transaction described below and publishes its committed result. The returned booking supplies the expiry and payment link only when all requested seats were claimed. The same request ID follows the request through queue replay.

## Deep dive: seat map caching

The seat map is read far more than it is written. Users browse availability for minutes before selecting seats. During a major sale, millions of users may poll the map every few seconds.

```python
def get_seat_availability(event_id: str) -> dict:
    cache_key = f"event:seats:{event_id}"

    # try cache first
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    # cache miss: query DB
    seats = db.query("""
        SELECT seat_id, section, row, number, status, price_tier
        FROM seats
        WHERE event_id = %s
        ORDER BY section, row, number
    """, event_id)

    # overlay lock status from Redis
    seat_map = {}
    for seat in seats:
        sid = seat['seat_id']
        lock_holder = r.get(f"seat:lock:{sid}")
        seat_map[sid] = {
            **seat,
            'status': 'held' if lock_holder and seat['status'] == 'available' else seat['status'],
        }

    # cache the merged result, short TTL during active sale
    r.setex(cache_key, 10, json.dumps(seat_map))  # 10-second TTL
    return seat_map
```

```typescript
import { createClient } from 'redis';

const client = createClient({ url: 'redis://redis-cluster:6379' });
await client.connect();

interface SeatRecord {
  seatId: string;
  section: string;
  row: string;
  number: number;
  status: string;
  priceTier: string;
}

interface SeatMapEntry extends SeatRecord {
  status: string; // may be overridden to 'held'
}

async function getSeatAvailability(eventId: string): Promise<Record<string, SeatMapEntry>> {
  const cacheKey = `event:seats:${eventId}`;

  // try cache first
  const cached = await client.get(cacheKey);
  if (cached) return JSON.parse(cached);

  // cache miss: query DB
  const seats = await db.query<SeatRecord>(
    `SELECT seat_id, section, row, number, status, price_tier
     FROM seats
     WHERE event_id = $1
     ORDER BY section, row, number`,
    [eventId]
  );

  // overlay lock status from Redis
  const seatMap: Record<string, SeatMapEntry> = {};
  for (const seat of seats) {
    const lockHolder = await client.get(`seat:lock:${seat.seatId}`);
    seatMap[seat.seatId] = {
      ...seat,
      status: lockHolder && seat.status === 'available' ? 'held' : seat.status,
    };
  }

  // cache the merged result, short TTL during active sale
  await client.setEx(cacheKey, 10, JSON.stringify(seatMap)); // 10-second TTL
  return seatMap;
}
```

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

type SeatRecord struct {
	SeatID    string `json:"seat_id" db:"seat_id"`
	Section   string `json:"section" db:"section"`
	Row       string `json:"row"     db:"row"`
	Number    int    `json:"number"  db:"number"`
	Status    string `json:"status"  db:"status"`
	PriceTier string `json:"price_tier" db:"price_tier"`
}

func getSeatAvailability(ctx context.Context, eventID string) (map[string]SeatRecord, error) {
	cacheKey := fmt.Sprintf("event:seats:%s", eventID)

	// try cache first
	cached, err := rdb.Get(ctx, cacheKey).Result()
	if err == nil {
		var seatMap map[string]SeatRecord
		if jsonErr := json.Unmarshal([]byte(cached), &seatMap); jsonErr == nil {
			return seatMap, nil
		}
	}

	// cache miss: query DB
	seats, err := dbQuerySeats(ctx, eventID)
	if err != nil {
		return nil, err
	}

	// overlay lock status from Redis
	seatMap := make(map[string]SeatRecord, len(seats))
	for _, seat := range seats {
		lockHolder, _ := rdb.Get(ctx, fmt.Sprintf("seat:lock:%s", seat.SeatID)).Result()
		if lockHolder != "" && seat.Status == "available" {
			seat.Status = "held"
		}
		seatMap[seat.SeatID] = seat
	}

	// cache the merged result, short TTL during active sale
	payload, _ := json.Marshal(seatMap)
	rdb.SetEx(ctx, cacheKey, string(payload), 10*time.Second) // 10-second TTL
	return seatMap, nil
}
```

With a 10-second TTL, the seat map can briefly show a seat another buyer has claimed. The reservation transaction rechecks each seat before it records a hold. On a conflict, the buyer can select another seat.

## Deep dive: idempotent booking

Suppose a worker commits the seat holds and its reply gets lost. The client retries with the original request ID. The reservation transaction uses that ID as its idempotency key so both attempts resolve to the same booking.

1. Validate a nonempty set of distinct seat IDs for one event. Insert the booking with a unique constraint on `(user_id, idempotency_key)` and `ON CONFLICT DO NOTHING RETURNING booking_id`. A successful insert claims the request. If another transaction won, read its committed booking in a new statement at READ COMMITTED isolation. Reject reuse of the key for a different event or seat set. Otherwise return the current booking status and original expiry.
2. For a new booking, lock its requested seat rows in sorted order with `SELECT ... FOR UPDATE`. Check that every row belongs to the event and is available or has an expired hold. If any seat fails, record a failed booking and commit without changing any seats.
3. Set all requested rows to held, record their booking ID and the same database-generated expiry, then commit the pending booking and holds together. Return that stored expiry on a replay. A transient database failure rolls back the transaction so a retry can attempt the claim again.

The worker’s Python, TypeScript and Go examples each call this transaction. A Redis admission key can reduce contention ahead of a new claim. Retries still resolve the stored booking before returning a result. Use a separate stable payment idempotency key with the provider when charging for a confirmed booking.

## Failure modes

**Redis outage.** The reservation transaction still enforces seat ownership. Keep the queue drain rate within measured database capacity. If that capacity is exhausted, pause new admissions until the backlog falls.

**Worker falls behind on Kafka topic**: queue position numbers grow, estimated wait times increase. Users may abandon. Add more worker instances to join the consumer group and split the partition load immediately.

**Payment timeout.** After the database hold expires, a later transaction can claim the seats for a new booking. A cleanup job marks expired bookings and releases any seats they still own. Late payment callbacks check the same ownership and expiry.

**Hot event (uneven partition load)**: all requests for one event land on one Kafka partition (if partitioned by event_id). One worker is overwhelmed while others are idle. Mitigate by partitioning by user_id or request_id instead, and using a per-event Redis counter to track inventory rather than partitioned queue depth.

## Key takeaways

At sale open, cap the rate at which workers drain the queue so PostgreSQL can finish transactions promptly. Redis admission keys reduce wasted work when many buyers choose the same seat. A booking becomes payable only when the database commits all of its seat holds.

Clients retry a lost response with the original idempotency key. The stored booking supplies the result and expiry. Payment confirmation checks seat ownership again before it marks the seats sold.

## References

- [Redis documentation: SET command with NX and PX options](https://redis.io/commands/set/)
- [Ticketmaster engineering: handling peak traffic](https://tech.ticketmaster.com/)
- [System Design Interview Vol 2, Alex Xu, Chapter 12](https://bytebytego.com/)
- [Martin Kleppmann: Distributed locks with Redis (Redlock)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)

## Related topics

- [Bitly case study](../bitly/), introduces Redis cache and Kafka patterns used here
- [Dropbox case study](../dropbox/), carries forward Kafka and ID generation
- [Facebook News Feed case study](../facebook-news-feed/), carries forward Redis sorted sets
- [Distributed Locking](../../distributed-locking/), full treatment of Redis lock patterns
- [Caching](../../caching/), seat map caching strategy
- [Message Queues](../../message-queues/), Kafka flash sale queue design
- [Rate Limiting](../../rate-limiting/), protecting the reservation endpoint from abuse
