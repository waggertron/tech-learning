---
title: "PulseTrail: a product design brief"
description: "An offline outdoor session recorder with explicit ownership, consent, and recovery boundaries."
date: 2026-07-20
tags: [ios, swift, case-study, pulse]
canonical: https://waggertron.github.io/tech-learning/posts/2026-07-20-pulsetrail-product-safety-privacy/
---

A walker finishes a session on their watch while their phone is out of range. Design a recorder that can recover that walk and show which intervals it captured. Emergency response, navigation, and clinical measurement fall outside the assignment.

## One useful vertical slice

Give each session a stable ID. Record start, pause, resume, and finish events along with timestamped samples on the device. Show gaps for intervals when recording was unavailable. Recover one interrupted session before adding maps, achievements, cloud sharing, or control from a second device.

## Model the durable state

```text
idle -> recording -> paused -> recording -> finished
             |                       |
             +-> interrupted --------+

Session(id, ownerDevice, status, lastSequence)
    +-> Sample(sessionID, sequence, time, value, unit, provenance)
```

Choose one device to accept changes to a session. Commands from the other device carry a session ID and sequence number so the owner can recognize a delayed pause or a repeated finish. Keep raw samples alongside their source and unit. Calculate distance or pace only for the intervals the samples support.

## Compare the main alternatives

If the phone owns the session, decide how a walker would record a trip with only the watch. Giving the watch ownership supports that trip and makes battery life and later transfer part of the design. Sending samples in batches reduces the number of transfers. The receiver still has to find gaps and recognize a batch it already saved.

## Budget energy across the session

Collecting a sample, updating the display, saving a checkpoint, and sending a batch can each run on a different schedule. Try a less frequent display refresh or a larger transfer batch while keeping the same sample requirements. After an interruption, check how much of the session survived.

Compare runs of the same duration outdoors. Record the phone and watch models, OS versions, starting battery levels, sampling intervals, transfer schedules, and when you interrupt the connection. Use replay tests for the recovery logic and the physical devices for energy and radio measurements.

## Walk through a failure

Suppose samples 1 through 20 are saved and the watch has sent 21 through 25 without receiving an acknowledgement. On restart, use the same session ID and compare the stored ranges before resending. If the walker revokes health or location access, explain which measurements have stopped and show the resulting gap.

## Acceptance scenarios

1. Replay start/pause/resume/finish and reject impossible transitions.
2. Transfer the same sample range twice and retain one logical sequence.
3. Restart after interruption and display the recorded interval plus any gap.
4. Verify consent revocation and deletion policy before collecting additional samples.
5. On a physical phone/watch pair, run the same outdoor recording with connected and delayed-transfer conditions. Record battery change, gaps, checkpoint recovery, and sampling/transfer settings.

## Implementation boundary

PulseTrail is a recording assignment for a phone and watch. For a runnable example of saving and reopening local records, see the [Field Notes capstone](../2026-07-19-swiftui-field-notes-capstone/).

## References

See [HealthKit](https://developer.apple.com/documentation/healthkit) for health data access and Apple’s [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) for watch interactions.

## Related topics

- [Apple platform selection](../2026-07-19-one-product-across-apple-platforms/)
- [Apple capability selection](../2026-07-19-widgetkit-live-activities/)

[Series reading guide](../series/zero-to-ios-hero/)
