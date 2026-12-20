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

## Validation plan
Recruit six game masters for a scripted encounter, then invite four to use the prototype for two real sessions. Measure how quickly they record reveals and answer who encountered a clue. Proceed if at least five of six complete the scripted task without help and at least three of four real-session testers choose to keep using it.

## Biggest risk
Recording knowledge can interrupt play while still giving a false sense of certainty. Treat an entry as evidence that a character encountered information, not proof that the player remembers or understands it. Keep actions brief and show the recorded source and session whenever the grid is inspected.
