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

## Score and correction rules
Accept signed integers from -99,999 to 99,999 per player per round, with a maximum of 200 rounds. Require an explicit value for every player; blank means unfinished, while zero is a valid score. Reject decimals and values outside the range without coercing them. Sum exactly the committed values, including negative scores.

Freeze player order after the first committed round, but allow nickname edits under stable player IDs. Do not merge players who share a nickname; show a distinct seat number. Tied totals share a rank, and seat order only determines display order within a tie. Choosing higher or lower totals changes ranking, never the stored scores.

Committing a round saves the entire row at once. A correction shows the old and new value, affected player, round, and resulting total before confirmation, then appends a correction record. Recalculate all totals from the corrected score sheet. Restarting the app must not remove correction history or turn an unsaved draft into a committed round.

## Recovery and export
Store sessions, players, rounds, and correction records under stable IDs. Save a committed row or correction in a single database transaction. Disable repeat submission while saving, and show a failed save as unsaved rather than moving on.

Export the score sheet and correction log as separate CSV files, plus a versioned JSON backup. Quote CSV fields correctly and encode nicknames so spreadsheet software treats them as text rather than formulas. Restore validates score ranges, roster references, and round completeness before importing into a new session. Explain that local browser storage can be cleared and offer a backup when finishing a session.

## Validation plan
Prepare a five-round reference sheet for six players, including zeroes, negative values, ties, duplicate nicknames, and an earlier-round correction. Verify totals and ranks independently before using it in six group sessions.

| Check | Method | Pass criterion |
| --- | --- | --- |
| Round entry | Time the last three routine rounds after setup | At least five groups have a median below 30 seconds without help |
| Completeness | Leave one player blank, then enter zero | Blank blocks commitment; explicit zero is saved correctly |
| Arithmetic and ties | Compare both ranking directions with the reference sheet | Every total and shared rank matches exactly |
| Correction clarity | Change a first-round score after round five | All six groups can identify the changed value and explain the new total |
| Save integrity | Double-tap commit and simulate an interrupted save | No duplicate rounds or partially committed rows |
| Recovery | Reopen offline, export, and restore into a fresh session | Scores, roster IDs, drafts, and correction history remain consistent |

Test integer limits, decimal rejection, nickname changes, and CSV nicknames beginning with spreadsheet formula characters. Compare restored totals with the independently calculated reference rather than trusting the app's exported totals alone. Include keyboard-only entry and readable labels that do not depend on color.

Invite each group to use the prototype for a second game with its own scoring. Continue if at least five choose it over paper and can retrieve an earlier score without help. Collect task timings, error counts, and voluntary feedback. If entry is slow, simplify the input flow before adding game presets; if arithmetic or recovery fails, fix that before further playtests.

## Biggest risk
Flexible score entry can be mistaken for automatic rule enforcement. Make the session's ranking direction visible and explain that players supply the scores. The app adds the entered values; it does not decide whether those values follow a game's rules.
