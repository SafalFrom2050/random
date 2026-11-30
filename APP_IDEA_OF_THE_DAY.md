# App Idea of the Day: Shelf Shuffle
Date: 2026-12-01 (Japan)

## Concept
A private exchange planner that helps a book club arrange a one-evening swap of books members are ready to give away.

## Target users
Small adult book clubs holding occasional in-person book swaps.

## Problem
A chat fills with book photos, but members cannot easily see who wants which copy. Several people may expect the same book while others bring copies nobody requested.

## Core workflow
1. A host creates an exchange and invites members.
2. Members list a few physical books and mark copies they would like.
3. The host reviews suggested assignments and publishes a handover list.
4. At the meeting, members confirm exchanges or release books that were not collected.

## MVP features
- Private event page and copy-specific book cards.
- Ranked interest lists.
- Suggested assignments with host review.
- Printable handover list and collection status.

## Build approach
Build a mobile web app with a relational database for events, members, copies, preferences, and assignments. Start with manual book entry and host sign-in. Give members private edit links scoped to one event.

## Validation plan
Pilot with four clubs over one exchange each. Compare planning effort and duplicate claims with their usual chat-based process.

## Biggest risk
A mathematically tidy allocation may feel unfair to participants. Make the assignment method visible and let the host resolve disagreements before publishing.

## Matching rules
Treat each physical copy as a separate listing, even when titles match. Assign at most one requested copy per member in the first round and never assign a member their own book. Process first choices before lower preferences; resolve competing claims through a recorded random draw. Run later rounds only after everyone with an eligible request has had a first-round chance. Show unassigned members and copies explicitly, and let the host preview changes before publication.

## Handover handling
Publishing locks the current assignments and generates the printable list. If a giver withdraws a copy, mark its assignment cancelled and flag the recipient for host review without silently substituting another title. A missed pickup returns the copy to its giver unless they explicitly release it to an open giveaway table. Keep the first version to gifts at one meeting; loans, shipping, payments, and ongoing catalogs remain outside the MVP.

## Pilot decision
Measure host planning time from collecting listings to publishing the handover list, excluding overnight waiting. Track duplicate expectations, withdrawals, and completed pickups separately. Advance if at least three of four hosts reduce active planning time by 25%, no copy has two published recipients, and at least 80% of responding members consider the assignment process understandable and fair. Record members who receive nothing rather than treating them as successful exchanges. Use member nicknames, revoke edit links when the event closes, and delete preferences 30 days later while retaining aggregate pilot counts.
