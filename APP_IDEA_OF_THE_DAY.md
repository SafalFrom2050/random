# App Idea of the Day: Round Ribbon
Date: 2026-12-29 (Japan)

## Concept
A shared, one-device score sheet for casual tabletop games that records each round, keeps running totals, and makes earlier score corrections visible to the whole table.

## Target users
Groups of two to eight friends playing games with manually assigned, additive round scores.

## Problem
Paper scores are easy to misread, and a calculator shows the total without explaining how the group reached it. An accidental entry or a correction several rounds later can leave players debating which number is current.

## Core workflow
1. Start a session, enter player nicknames, and choose whether higher or lower totals rank first.
2. Enter each player's score for a round.
3. Review the entire round together before committing it.
4. Check totals and round history between turns.
5. Correct a mistaken entry or finish the session and export the score sheet.

## MVP features
- Two to eight players with a fixed roster for each session.
- Signed whole-number round scores and automatic totals.
- A round-review screen that catches unfilled entries.
- A visible correction log with recalculated totals.
- Offline session recovery and CSV export.

## Build approach
Build a mobile web app with setup, round entry, review, and a compact score table. Cache the app after its first load and store sessions locally. Keep drafts separate from committed rounds so closing a form cannot add a partial result. Use large touch controls, text labels, and a landscape table view. Game-specific rule engines, accounts, shared-device synchronization, payments, and public leaderboards are outside the MVP.

## Validation plan
Ask six groups to record a scripted five-round game, including negative scores and a late correction. Continue if at least five groups finish without facilitator help, enter a routine round in under 30 seconds, and choose to use the prototype in a second game. Require every total to match a separately calculated reference sheet.

## Biggest risk
Flexible score entry can be mistaken for automatic rule enforcement. Make the session's ranking direction visible and explain that players supply the scores. The app adds the entered values; it does not decide whether those values follow a game's rules.
