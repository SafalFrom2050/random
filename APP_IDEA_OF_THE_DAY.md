# App Idea of the Day: Clue Fold
Date: 2026-12-08 (Japan)

## Concept
A planning tool for creating a short printable puzzle hunt and checking that every clue leads somewhere before guests arrive.

## Target users
Adults hosting small puzzle evenings for friends at home or in a booked private room.

## Problem
A host can write clever individual clues yet accidentally leave a missing answer, an ambiguous destination, or a hint that gives away the wrong puzzle. Discovering the mistake during play interrupts the evening.

## Core workflow
1. Create numbered clue cards with an expected answer and the next card it unlocks.
2. Add optional hints and a host-only placement note.
3. Run a walkthrough that follows the answers through the whole hunt.
4. Export separate player cards and a host answer sheet for printing.

## MVP features
- Clue editor with explicit answer-to-card links.
- Missing-link and unreachable-card checks.
- Host walkthrough with revealable hints.
- Printable player pack and separate answer sheet.

## Build approach
Build a local browser app with structured project storage and client-side PDF export. Represent clues and links as a small directed graph. Start with linear hunts of three to twelve cards; automatic puzzle generation, online player tracking, and branching team races are outside the MVP.

## Validation plan
Recruit six first-time hunt hosts to prepare a five-card game. Observe planning, print preparation, and a small playtest with their friends.

## Biggest risk
Structural checks can make a hunt look ready even when the clue itself is confusing. Label the check as a link audit and require a human playthrough before printing the final pack.

## Link audit rules
Require exactly one start card and one explicit finish card. Every other card must point to a valid next card; flag cycles, self-links, duplicate card numbers, and cards unreachable from the start. Deleting a destination leaves a visible broken link rather than reconnecting the hunt automatically. Keep acceptable answer variants as host notes for the paper game. The audit checks structure only and cannot determine whether a riddle has another plausible answer.

## Printing and hints
Player cards contain only the clue text and a neutral card number. Host placement notes, answers, next-card links, and hints belong in a separately generated host PDF. Show previews of both packs before export and label the files clearly. Number hints by clue and order them from a nudge to a full reveal so the host can choose how much help to give. Editing a clue after export marks that export outdated and asks the host to regenerate both packs from the same project version. Provide a JSON project export for backup; images and rich page layout are deferred.

## Pilot decision
Give hosts a sample project containing a broken destination, an unreachable card, and a cycle before they create their own hunt. Continue if at least five of six identify and resolve all three problems without assistance and produce their player pack within 30 minutes. Audit every printed player card for answer or placement-note leaks; any leak blocks expansion until fixed. During the playtest, record interruptions caused by missing links separately from ambiguous clues. Ask hosts whether the tool saved preparation effort compared with their normal notes, and revise the editor if they still need a separate spreadsheet to track the route.
