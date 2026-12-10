---
title: "NeighborLink: a product design brief"
description: "A local listings and messaging design whose trust rules survive offline work and retries."
date: 2026-07-20
tags: [ios, swift, case-study, neighbor]
canonical: https://waggertron.github.io/tech-learning/posts/2026-07-20-neighborlink-product-trust-moderation/
---

A neighbor sending a message about a used bicycle loses their connection just after tapping Send. While the phone is offline, the seller blocks them. Design the listing and conversation together so a retry respects the block.

## One useful vertical slice

Let a signed-in neighbor draft and publish a text listing through a local service, start a conversation about it, report a problem, and block contact. Payments, ranked discovery, precise public locations, and media uploads can wait.

## Model the durable state

```text
Account(id, status)
    +-> Listing(id, authorID, visibility)
            +-> Conversation(id, participants)
                    +-> Message(clientID, serverSequence, status)

message: draft -> queued -> acknowledged
                    |          |
                    +-> retry  +-> visible
```

Have the service check the current account on every listing and conversation request. A cached participant list can be stale by the time a message arrives. Decide what a block does to open conversations, queued messages, and notifications, then apply those rules at the service.

## Moderate an explicit report

```text
submitted -> triaged -> decided -> notified
                          |
                          +-> appealed -> reviewed -> upheld or revised
```

Blocking stops contact according to the account’s rules. Reporting asks a moderator to decide what happens to the listing or account. Record the report, its subject, the decision, the reason, who made it, and when. An appeal adds another decision to that history. Tell affected users the outcome while keeping the reporter’s details and private review notes out of the response.

## Compare the main alternatives

For the simplest version, send text directly to the service and tell the sender when the network is unavailable. For offline sending, save the message in an outbox with its original account and a stable client ID. The sender should be able to see whether a message is still waiting or the service has acknowledged it.

## Walk through a failure

If the service accepted the message before the connection dropped, replaying its ID should recover the original acknowledgement and sequence number. If access has since changed, show a failure without displaying protected conversation details. Apply the same current-account and block checks when someone opens an old notification.

## Acceptance scenarios

1. Send the same client ID twice and display one acknowledged message.
2. Switch accounts with a queued write and prevent it from being sent as the new account.
3. Report and block a participant, then verify notifications and conversation access follow policy.
4. Restore an expired or deleted listing route into a recoverable state.
5. Submit a report, record a reasoned decision, appeal it, and revise the outcome while preserving the original actor/reason history and reporter privacy.

## Implementation boundary

NeighborLink is a design assignment with a local service contract. The [Field Notes capstone](../2026-07-19-swiftui-field-notes-capstone/) provides a runnable example of local persistence for the draft and outbox work.

## References

See [User Notifications](https://developer.apple.com/documentation/usernotifications) for notification delivery and Apple’s [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) for the reporting and blocking controls.

## Related topics

- [Apple platform selection](../2026-07-19-one-product-across-apple-platforms/)
- [Apple capability selection](../2026-07-19-widgetkit-live-activities/)

[Series reading guide](../series/zero-to-ios-hero/)
