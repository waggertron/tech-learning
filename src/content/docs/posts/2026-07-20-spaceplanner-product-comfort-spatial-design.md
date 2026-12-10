---
title: "SpacePlanner: a product design brief"
description: "A bounded spatial layout assignment with reversible edits, tracking loss, and nonspatial alternatives."
date: 2026-07-20
tags: [ios, swift, case-study, space]
canonical: https://waggertron.github.io/tech-learning/posts/2026-07-20-spaceplanner-product-comfort-spatial-design/
---

Would a table fit better against the wall if you turned it sideways? Design a room planner that lets someone try the change, judge its scale, and undo it. Someone using a window and numeric controls should be able to make the same edits.

## One useful vertical slice

Start with one room, its dimensions, and a few pieces of furniture. Let the user select, move, rotate, undo, save, and reopen an arrangement in a bounded view. Leave shared editing, arbitrary asset imports, physics, and scanning an entire home for later.

## Model the durable state

```text
Project(id, roomDimensions, revision)
    +-> Placement(id, assetID, position, orientation)

select -> preview transform -> validate -> commit command
              |                              |
              +-> cancel                     +-> undo
```

Save each piece’s ID, position, and orientation in the project. A drag previews the proposed position until the user commits it. Keep the previous values with the edit so Undo can restore them exactly. The project should still know where a chair belongs if its model fails to load.

## Compare the main alternatives

A window gives the user a list and precise numeric controls. Try a volume when seeing the furniture together at scale would help someone choose between two layouts. Check snapping against the room’s real dimensions. If you propose an immersive view, describe the decision it improves and give the user a clear way to leave.

## Walk through a failure

If tracking drops halfway through a move, discard the uncertain preview and show the last committed placement. If an asset fails to load, identify the missing piece and retain its saved position. If saving fails, keep the current edits on screen and let the user retry.

## Acceptance scenarios

1. Move and rotate an item, undo both commands, and recover the exact prior placement.
2. Interrupt a preview before commit and retain the last accepted project revision.
3. Save and reopen with one missing asset while preserving all placement records.
4. Complete equivalent edits without direct spatial gestures, then assess comfort on physical hardware.

## Implementation boundary

SpacePlanner is a spatial design assignment. Undo and save behavior can be tested with placement records alone. Assess reach, comfort, and the exit controls on hardware. The [Field Notes capstone](../2026-07-19-swiftui-field-notes-capstone/) provides a working example of saving local edits.

## References

See [RealityKit](https://developer.apple.com/documentation/realitykit) for rendering furniture and Apple’s [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) for spatial interaction and comfort.

## Related topics

- [Apple platform selection](../2026-07-19-one-product-across-apple-platforms/)
- [Apple capability selection](../2026-07-19-widgetkit-live-activities/)

[Series reading guide](../series/zero-to-ios-hero/)
