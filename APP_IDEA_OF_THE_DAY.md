# App Idea of the Day: Cluster Desk
Date: 2027-01-01 (Japan)

## Concept
A small, local workspace for grouping text observations into themes while preserving the source reference of every note. It helps a researcher move from a pile of observations to a reviewable theme board.

## Target users
Solo product designers, developers, and small teams reviewing a modest set of interview or usability-test notes together on one screen.

## Problem
Sticky-note boards make themes visible, but copied observations can lose their connection to the original session. A polished summary may also hide ungrouped notes or imply that a theme has more independent support than it actually does.

## Core workflow
1. Paste observations as separate cards and assign source labels such as Session A.
2. Create a few provisional themes and move cards into them.
3. Inspect each theme's observations and source labels, renaming or splitting it as needed.
4. Review the ungrouped pile and deliberately mark notes that remain unresolved.
5. Export a readable theme report and an editable project backup.

## MVP features
- Up to 100 plain-text observation cards with stable IDs and source references.
- Named themes and a permanent ungrouped area.
- Dragging plus keyboard-accessible move controls.
- Counts of cards and distinct source labels per theme.
- Markdown report export and versioned JSON backup.

## Grouping rules
A card belongs to one theme or the ungrouped area. Moving it changes membership without copying the observation. If a note contains two ideas, let the researcher split it into two new cards that retain a link to the original; keep the original in a separate superseded list that is excluded from active theme counts.

Theme names are interpretations supplied by the researcher. Keep them visibly separate from observation text. Renaming or deleting a theme never edits or deletes its cards; deleting returns them to ungrouped. Allow an optional theme explanation, but keep the supporting cards accessible.

Count distinct source labels exactly as entered after the user confirms label normalization. Do not treat card counts as participant counts or percentages. Show notes with missing source labels explicitly. A source reference is a manual pointer, not verification of what a participant said.

## Build approach
Build a desktop web app with a card list, theme columns, and a source-detail panel. Render text as text and keep the original pasted content alongside any edited wording. Store projects, cards, source labels, and membership changes in a local database under stable IDs. Save each move or split atomically and provide undo.

The initial version supports manual paste and editing, with no audio, recordings, file attachments, automated clustering, generated summaries, multi-user editing, or cloud accounts. Keep imported content on the device. A single-screen workflow is sufficient to test whether the grouping interaction is useful.

## Export and recovery
Generate a Markdown report listing each theme, its explanation, card IDs, source references, and observations. Include unresolved notes and disclose any missing source labels. Offer a preview so the researcher can inspect the content before sharing it.

A JSON backup preserves original text, edits, splits, source labels, and theme membership. Validate references and schema version before restoring into a new project. Explain that browser storage can be cleared and that a report alone is not an editable backup.

## Validation plan
Ask six researchers to group the same 30 prepared observations from five fictional sessions, including repeated wording from different sources, two mixed-idea notes, and three notes without source labels.

Proceed if at least five finish within fifteen minutes without help, can trace five sampled cards to their sources, and find all three missing-source notes before export. Verify that moving, splitting, undoing, and deleting a theme never loses an active observation or inflates the distinct-source count.

Restore an exported project in another browser and compare card IDs, original text, split links, and theme membership exactly. Invite participants to use it for one small real synthesis task, keeping their content private, and continue if at least four choose it over their existing method. If source tracing fails, fix card detail and export clarity before adding automation.

## Biggest risk
A tidy board may make an interpretation look more representative than the underlying notes justify. Keep source diversity, unresolved observations, and original wording visible. The tool organizes evidence; the researcher remains responsible for interpreting it and deciding whether the sample supports a claim.
