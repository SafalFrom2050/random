# App Idea of the Day: Room Reset
Date: 2026-12-02 (Japan)

## Concept
A visual checklist that helps community-room users put furniture and supplies back where they belong after an event.

## Target users
Volunteer-run community centers and clubs sharing multipurpose rooms.

## Problem
“Leave the room as you found it” is difficult when the next organizer was not there for setup. Chairs end up in the wrong stack, tables block storage, and volunteers spend the next morning reconstructing the layout.

## Core workflow
1. A room steward creates a reset guide with reference photos and a few checklist steps.
2. The event organizer opens the guide from the room's QR sign.
3. During pack-down, the organizer checks each step and flags anything they cannot restore.
4. The steward reviews unresolved items before the next booking.

## MVP features
- Room-specific reference photos and ordered reset steps.
- Account-free session checklist.
- Exception notes for missing or damaged items.
- Steward review queue and printable guide.

## Build approach
Build a mobile web app with steward sign-in, private image storage, and a relational database for guide versions and reset sessions. Snapshot the current guide into each session so later edits do not change an organizer's checklist halfway through.

## Validation plan
Pilot with two rooms across ten events each. Compare time spent correcting room layouts before the next booking with the rooms' existing signs and instructions.

## Biggest risk
People may tick every box without inspecting the room. Keep steps concrete and visible, such as “six folded tables in the marked rack,” and treat completion as a user report that the steward can verify.

## Exceptions and pilot decision
Give every step three states: not checked, done, and could not complete. An exception remains visible even if the organizer finishes the rest of the checklist. Flagging damage sends it to the steward queue without marking the room unavailable automatically; the steward makes that decision. Use reference photos without people, avoid asking for organizer names, and let the venue close expired reset links after review.

Have the steward inspect the same five essential reset points before each next booking, recording mismatches and correction minutes. Continue if both rooms reduce median correction time by 30% relative to baseline and at least 80% of event organizers finish the guide in under three minutes. Report unchecked sessions and falsely reported completions separately. If a room already needs almost no correction, assess whether organizers can reset it without asking staff for help rather than claiming a time saving.
