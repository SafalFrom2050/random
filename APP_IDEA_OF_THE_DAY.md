# App Idea of the Day: Rename Rehearsal
Date: 2026-12-12 (Japan)

## Concept
A desktop tool that lets people preview and check a batch of file renames before applying them, with a saved record for recovery.

## Target users
Freelance photographers and small creative teams organizing exported images or client deliverables.

## Problem
A naming rule that looks right on one file can produce duplicates, lose useful numbering, or change an extension across an entire folder. Discovering that after renaming means manually reconstructing the old names.

## Core workflow
1. Select files from one folder and choose a prefix, sequence, or text-replacement rule.
2. Review a before-and-after table and fix flagged names.
3. Save the plan and explicitly apply the reviewed changes.
4. Inspect the result or use the saved mapping to prepare an undo preview.

## MVP features
- Prefix, sequence numbering, and literal text replacement.
- Before-and-after preview with conflict indicators.
- Explicit file ordering and extension preservation.
- Saved rename journal and reviewed undo operation.

## Build approach
Build a Python desktop app with a native folder picker, a table interface, and local JSON journals. Restrict the pilot to regular files in one folder without recursion. Keep the naming engine separate from filesystem operations and use a two-phase rename process for swaps.

## Validation plan
Recruit eight creators and test on copies of representative deliverable folders. Observe their ability to identify a bad rule, complete a valid rename, and recover the original names.

## Biggest risk
A preview may become stale when another application changes the folder. Recheck the files and destination names immediately before applying the plan, and stop when the reviewed assumptions no longer hold.

## Preview and conflict rules
Show every selected file in a fixed, user-visible order before assigning sequence numbers; changing the order invalidates the prior preview. Keep extensions unchanged by default and treat replacement as literal text, not a regular expression. Check duplicate destinations, invalid names, and conflicts with unselected files using the target filesystem's naming behavior, including case-only differences. Revalidate at execution rather than relying on preview checks alone. Never overwrite an existing destination; require all flagged conflicts to be resolved before enabling Apply.
