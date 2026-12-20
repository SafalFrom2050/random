# App Idea of the Day: Clue Ledger
Date: 2026-12-21 (Japan)

## Concept
A compact notebook for tabletop role-playing game masters that tracks which characters have encountered each clue, where it appeared, and which unresolved story threads still depend on it.

## Target users
Game masters running small mystery or investigation campaigns for three to six players, particularly when sessions are several weeks apart.

## Problem
Session notes record what happened but rarely make it easy to answer "Who actually saw the letter?" A game master may accidentally assume the entire party knows a clue, repeat a reveal unnecessarily, or leave an important lead forgotten between sessions.

## Core workflow
1. Create a campaign, add characters, and draft a handful of clues.
2. Link each clue to a story thread and a scene or source.
3. During play, tap the characters who encounter a clue and record a short context note.
4. At session end, review open threads and clues encountered by only part of the party.
5. Before the next session, open a compact recap of recorded reveals and unresolved leads.

## MVP features
- Searchable clue cards with title, source, private notes, and linked threads.
- A clue-by-character grid with quick reveal recording.
- Session history and a correction action for mistaken entries.
- Filters for unrevealed clues, partial-party reveals, and open threads.
- Local campaign backup and restore.

## Reveal and correction rules
Use three visible per-character states: not recorded, encountered, and uncertain. "Not recorded" must never be presented as proof that a character does not know something. Record an encountered state only through a deliberate action, with a session and optional scene note. Let the game master mark an older entry uncertain when their notes disagree.

A "whole party" action previews the currently active characters before saving. A character who joins later does not inherit earlier reveals, and retiring a character preserves their history. Sharing a clue within the fiction is another explicit reveal event; the app does not infer it from characters being in the same scene.

Keep clue text separate from reveal events. Editing a clue's private explanation must not change who encountered it. Offer a short player-facing wording field for the game master's own reference, without sending anything to players. Correcting a mistaken reveal records the changed characters and reason in the session log, then updates the grid.

Thread status is manually set to open, resolved, or dropped. Learning every linked clue does not automatically resolve a thread. The recap highlights threads with no recorded reveals as prompts for review rather than declaring the story blocked.

## Build approach
Build a tablet-friendly web app with campaign setup, clue cards, a character grid, and a session recap. Keep all data on the game master's device and save after each action. Start with manual notes and explicit character selection. Player accounts, automated transcription, generated mysteries, virtual tabletop integrations, and shared player views are outside the MVP.

## Data and interaction design
Store campaigns, characters, sessions, clues, threads, and reveal events under stable IDs. Events include the affected characters, recorded state, source session, and timestamp. Save each multi-character action and resulting grid state in one local database transaction. A correction refers to the original event so the recap can distinguish a correction from a new fictional reveal.

Provide keyboard navigation and labeled states alongside color. On a phone, use a clue card with a character checklist instead of squeezing the entire grid into the screen. Show confirmation after saving and keep the latest action available for correction. Preserve draft notes separately so an unfinished note does not count as a reveal.

Backups use a versioned JSON format. Validate IDs and references before restoring into a separate campaign copy, with no automatic merging. Include a readable Markdown export for the game master's personal notes. Explain that local browser storage can be cleared and prompt for a backup at session end; downloading a backup does not prove it has been stored elsewhere safely.

## Validation plan
Start with six game masters using the same prepared mystery: five characters, twelve clues, and three threads. Include a private reveal to two characters, an in-fiction retelling, a late-joining character, an uncertain old note, and a mistaken whole-party action.

| Decision gate | Measurement | Target |
| --- | --- | --- |
| Recording speed | Time five prewritten reveal actions after a brief introduction | Median under eight seconds, with no wrong-character records left uncorrected |
| Knowledge lookup | Ask ten questions per tester against the scripted event history | At least 57 of 60 answers match the recorded encounters, including uncertain entries |
| Late arrival | Add a character after an earlier whole-party reveal | No historical reveal is inherited in any test |
| Correction clarity | Correct the mistaken whole-party action and inspect the recap | All six testers find both the corrected state and its reason |
| Recovery | Export and restore the prepared campaign in another browser | All IDs, reveal states, thread links, and corrections match |

Then invite four testers to use it for two real sessions. Ask them to tally moments when logging interrupts conversation and note whether a recap helps them prepare the next session. Continue if at least three use it in both sessions, report no more than two disruptive logging pauses per session, and choose to keep using it. Do not collect recordings or campaign text; task timings, error counts, and voluntary feedback are enough.

If recording is too slow, simplify the character picker before adding features. If lookup accuracy is poor, revise state wording and source visibility, then repeat the scripted task. Do not expand into player sharing until the game-master-only workflow proves useful.

## Biggest risk
Recording knowledge can interrupt play while still giving a false sense of certainty. Treat an entry as evidence that a character encountered information, not proof that the player remembers or understands it. Keep actions brief and show the recorded source and session whenever the grid is inspected.
