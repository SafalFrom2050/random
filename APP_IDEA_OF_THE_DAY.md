# App Idea of the Day: Rally Roster
Date: 2026-12-06 (Japan)

## Concept
A session organizer that suggests the next doubles lineup for a casual badminton group, giving waiting players a turn and reducing repeated partnerships.

## Target users
Volunteer organizers running social badminton sessions with one or two courts and eight to sixteen adult players.

## Problem
Choosing the next four players interrupts play. New arrivals can be overlooked, friends repeatedly pair together, and the organizer has to remember who just sat out.

## Core workflow
1. Create a session, add player nicknames, and mark who is ready to play.
2. When a court is free, review a suggested four-player lineup and its two pairs.
3. Confirm who actually starts; record the game as finished when the court clears.
4. Pause departing or resting players and continue rotating until the session ends.

## MVP features
- Ready, resting, and playing player states.
- Next-game suggestions with a short explanation.
- Games-played counts and recent partner history.
- Manual lineup edits, undo, and a session summary.

## Build approach
Build an offline Flutter app with SQLite for one organizer's device. Use a deterministic heuristic over eligible players and recent games; save lineup confirmation and player-state changes in one transaction. Make the suggestions reproducible from recorded session state. Start without accounts, skill rankings, scores, or competitive tournament brackets.

## Validation plan
Pilot with four existing social groups. Observe one baseline session and two app-assisted sessions per group, recording organizer effort between games and repeated partnerships.

## Biggest risk
A fair-looking rotation may clash with preferences or physical rest needs. Let players rest without penalty, explain suggestions in plain language, and leave final decisions with the organizer.

## Rotation rules
Only suggest players marked ready and not already on a court. First select those with the fewest completed games since joining, breaking ties by longest time ready without playing. Count a game at completion; during play, exclude its participants from every other court's suggestions. Among the selected four, choose the pairing with the fewest previous shared games, using a stable nickname order for any remaining tie. New arrivals join the current rotation with the ready group's minimum completed-game count as their scheduling offset, so they do not receive a string of catch-up games. Show actual games played separately from that offset.

Previewing a lineup changes nothing. Confirmation checks that all four players are still ready before reserving them. Manual changes are allowed and recorded. If fewer than four are ready, show who is waiting rather than filling places with resting players. Undoing a mistaken completion restores the previous court and player states together.

## Pilot decision
Time from a court becoming free until the next lineup is agreed, excluding breaks requested by players. Continue if at least three of four groups cut median selection time by 30%, repeat partnerships per ten games do not increase, and at least 80% of responding players find the rotation understandable. Record organizer overrides and their reasons separately; frequent rest-related overrides call for a clearer ready/resting flow before adding skill balancing. Delete player nicknames when a session is removed and export only aggregate counts by default.
