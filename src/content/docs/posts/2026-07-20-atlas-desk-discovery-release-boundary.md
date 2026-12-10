---
title: "Atlas Desk: a product design brief"
description: "A local research notebook that preserves capture, retrieval, and export across phone, tablet, and desktop."
date: 2026-07-20
tags: [ios, swift, case-study, atlas]
canonical: https://waggertron.github.io/tech-learning/posts/2026-07-20-atlas-desk-discovery-release-boundary/
---

A researcher saves a quotation on a phone, annotates the source on an iPad, and later exports it from a Mac. Design a notebook in which the reader of that export can tell exactly which passage the researcher marked.

## One useful vertical slice

Import one text source. Select a passage, attach a note, find it again by title or tag, and export it with its source. Keep collaboration and other file formats for later. A single source is enough to discover what happens to a citation when someone edits the text.

## Model the durable state

```text
Document(id, source, revision)
    +-> Passage(documentID, range, excerpt)
            +-> ResearchNote(id, passageID, body, tags)

import -> validated source -> committed records -> indexed -> searchable
                                    |
                                    +-> export snapshot
```

Save the excerpt and the source revision along with the character range. Inserting a paragraph near the top of the document can otherwise make the same range point to a different quotation. Build the search index from committed records so you can recreate it after a failed update. Treat an attachment as part of the notebook once its owner record is saved.

## Compare the main alternatives

A file snapshot can hold a small notebook. A database can query passages and notes across many documents. In either case, decide which record owns each imported file. If you later synchronize two conflicting edits, keeping both copies gives the researcher a choice. An automatic merge needs a rule for preserving both the wording and the citation.

## Walk through a failure

Interrupt an import after copying the source but before saving its record. Retry and check that the notebook contains one source. If indexing fails later, show that search is catching up while the saved document stays available. If an edit invalidates a passage range, show the saved excerpt so the researcher can select its new location.

## Acceptance scenarios

1. Import a source, attach a note, relaunch, and retrieve both by a tag.
2. Interrupt indexing, restart it, and produce the same search results without duplicate notes.
3. Start an export, then change the draft. Verify that the exported notes and passages all refer to the revision selected at the start.
4. Delete a source and verify the documented passage/note/attachment policy.

## Implementation boundary

Atlas Desk is a project assignment. For a working notebook you can run before designing import and export, see the [Field Notes capstone](../2026-07-19-swiftui-field-notes-capstone/).

## References

For the database version, see [SwiftData](https://developer.apple.com/documentation/swiftdata). For interaction and accessibility across devices, see Apple’s [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).

## Related topics

- [Apple platform selection](../2026-07-19-one-product-across-apple-platforms/)
- [Apple capability selection](../2026-07-19-widgetkit-live-activities/)

[Series reading guide](../series/zero-to-ios-hero/)
