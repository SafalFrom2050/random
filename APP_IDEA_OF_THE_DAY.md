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
