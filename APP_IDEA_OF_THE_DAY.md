# App Idea of the Day: Story Baton
Date: 2026-12-18 (Japan)

## Concept
A pass-the-phone party game in which each player continues a story after seeing only the previous contribution's final sentence, followed by a full-story reveal.

## Target users
Groups of three to eight adult friends looking for a short creative game around one table.

## Problem
Collaborative stories can be dominated by the quickest speaker. A paper-based hidden-story game gives everyone a turn, but folding, passing, and deciphering handwriting interrupts the flow.

## Core workflow
1. Choose player nicknames, the number of rounds, and an optional opening prompt.
2. Each player privately reads the available final sentence and writes a short continuation.
3. A neutral handover screen hides the story before the phone passes to the next player.
4. After the final turn, reveal the complete story and optionally save a text copy.

## MVP features
- One-device turn order for three to eight players.
- Hidden contributions with an explicit handover screen.
- One- or two-round games and editable opening prompts.
- Full-story reveal and local text export.

## Turn rules
Ask players to enter the contribution body and a separate final sentence so the game does not have to guess sentence boundaries across languages. Preview exactly what the next player will see before submission. Submitting locks the turn and returns to a neutral screen; the next player taps their nickname to reveal the prompt. Allow a skip that preserves the last available sentence. Never reveal earlier contributions during an active game. Offer a shared decision to end early and reveal what has been written.

## Build approach
Build an offline mobile web app with a simple state machine for setup, writing, handover, and reveal. Save each submitted turn and the next-player index together in local browser storage. On reopening an unfinished game, show the neutral handover screen rather than private text. Keep the first release text-only, without accounts, networking, public stories, or automated writing.

## Validation plan
Recruit six groups for two games each. Observe setup time, accidental reveals, handover confusion, and whether quieter members get their expected turns. Continue if at least five groups finish their first game without facilitator help and choose to play the second. Require zero unintended displays of earlier contributions during observed handovers; fix any such issue before expanding the pilot. Ask whether separate final-sentence entry feels useful or cumbersome, and shorten the writing form if it repeatedly delays turns.

## Biggest risk
The interface can hide too much context and leave players staring at a blank page. Keep an optional opening theme visible throughout, provide a small set of built-in starter prompts, and test whether the final-sentence format supplies enough direction without exposing the whole story.

## Data and scope
Keep stories on the device and provide a clear delete-game action. Export only after the reveal, with a preview of whether nicknames are included. Explain that hiding turns within the game is a social play feature, not a secure barrier against someone inspecting the device.
