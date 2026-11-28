# App Idea of the Day: Screen Seat
Date: 2026-11-29 (Japan)

## Concept
A small decision page that helps a film club choose a movie its members have not already seen, within the time available.

## Target users
Private film clubs and friend groups of four to twelve people planning a regular movie night.

## Problem
A group chat produces many suggestions but buries practical constraints: someone has already watched a title, another cannot stay for a long film, and nobody knows which proposal actually has broad interest.

## Core workflow
1. A host creates a session with a maximum runtime and a response deadline.
2. Members add a few titles with manually entered runtimes.
3. Each member marks interest and whether they have already seen each title.
4. The host reviews eligible candidates and confirms the choice.

## MVP features
- Private session link with a short candidate list.
- Interest, already-seen, and no-preference responses.
- Runtime filtering and a transparent results table.
- Host confirmation and a read-only final-choice view.

## Build approach
Build a mobile web app with a relational database for sessions, candidates, and member responses. Give each invited member a private response token. Use manual title entry without a streaming catalog integration in the first release.

## Validation plan
Test with six existing film groups across two movie nights each. Compare active discussion time and whether members consider the final choice acceptable with their usual group-chat method.

## Biggest risk
Ranking can make a social choice feel more rigid without ending the discussion. Keep the host in control and show the raw responses so the group can understand tradeoffs.

## Selection rules and pilot decision
Count interest once per member and title. Keep “not responded” distinct from “no preference.” Filter out titles longer than the session limit, flag missing runtimes, and show already-seen counts alongside interest rather than treating them as automatic vetoes. Break tied interest scores by fewer already-seen responses, then leave any remaining tie to the host. Lock responses when the host confirms; reopening the decision visibly clears the confirmation.

Time active discussion from the first suggestion until confirmation, excluding overnight waiting. Continue if at least four of six groups reduce that time by 25% and at least 80% of responding members rate the outcome acceptable. Ask nonresponders why they skipped the page and report their numbers separately. The host checks viewing availability before confirming; the app does not claim a title is available on any service.
