---
title: "ScreenRoom: a product design brief"
description: "A television catalog and playback design with separate focus, access, player, and progress lifetimes."
date: 2026-07-20
tags: [ios, swift, case-study, screen]
canonical: https://waggertron.github.io/tech-learning/posts/2026-07-20-screenroom-product-content-model/
---

A viewer pauses a film, comes back later, and finds the catalog in a different order. Design ScreenRoom so that the remote can take them back to that film and playback resumes where their profile left off.

## One useful vertical slice

Use a local catalog with one playable video. Track the selection and the player’s loading, playing, paused, failed, and ended states. Save the viewer’s position. Subscriptions, downloads, account linking, and recommendations can wait until the viewer can leave and return reliably.

## Model the durable state

```text
CatalogItem(id, mediaReference)
Profile(id) -> PlaybackProgress(profileID, itemID, position)
PlaybackSession(id, itemID, status)

selected -> loading -> playing -> paused -> playing -> ended
                |          |
                +-> failed <-+-> interrupted
```

Keep the player in a session that outlives an individual catalog cell. The cell reports which title the viewer chose. Save progress by profile ID and title ID so moving a film to another shelf leaves its resume point intact. Check access separately because a title can remain visible after permission to play it expires.

## Compare the main alternatives

Start with system playback controls. Before adding a custom overlay, identify the interaction it supplies and test how it handles focus, subtitles, accessibility, interruptions, and remote commands. Save progress on pause and at regular intervals during playback. Choose the interval by deciding how much viewing a person could reasonably repeat after a crash.

## Walk through a failure

If playback stalls, keep the title and its last saved position while the stream buffers. Offer a retry if playback fails. If a catalog update removes the focused item, move focus to a nearby item the viewer can select. After a profile switch, check the new profile’s access and load its own resume point.

## Acceptance scenarios

1. Refresh the catalog while playing and verify that the session is not recreated.
2. Pause, relaunch, and resume the same profile/title within the documented position policy.
3. Simulate stall, failure, retry, and interruption without losing selected identity.
4. Navigate with a remote and subtitles enabled, then verify an accessible return to the catalog.

## Implementation boundary

ScreenRoom is a playback design assignment using a local video. For a runnable SwiftUI example of saving state between launches, see the [Field Notes capstone](../2026-07-19-swiftui-field-notes-capstone/).

## References

Start with the playback controls in [AVKit](https://developer.apple.com/documentation/avkit). For focus and remote interaction, see Apple’s [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).

## Related topics

- [Apple platform selection](../2026-07-19-one-product-across-apple-platforms/)
- [Apple capability selection](../2026-07-19-widgetkit-live-activities/)

[Series reading guide](../series/zero-to-ios-hero/)
