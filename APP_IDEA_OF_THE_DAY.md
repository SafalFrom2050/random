# App Idea of the Day: Route Rehearsal
Date: 2026-12-03 (Japan)

## Concept
A timed walkthrough tool that helps volunteer event organizers check whether their setup plan fits the time available before doors open.

## Target users
Small community-event teams setting up workshops, club exhibitions, or local talks in borrowed venues.

## Problem
A run sheet lists tasks but often ignores the minutes needed to carry supplies between storage, reception, and the main room. Those gaps appear only on event day, when the team has little time to adjust.

## Core workflow
1. Create a setup plan with named stops, tasks, and estimated durations.
2. Walk the plan at the venue, tapping arrival and completion for each stop.
3. Compare estimated and observed task and travel times.
4. Adjust the plan and export a concise setup sheet for volunteers.

## MVP features
- Ordered stops with plain-language location notes.
- Separate task and travel timers.
- Pause, skip, and interruption notes.
- Estimated-versus-observed timeline and printable plan.

## Build approach
Build an offline Flutter app with SQLite. Record timer intervals using a monotonic clock while running and persist completed intervals after every transition. Store one rehearsal per plan version, keeping estimates separate from observations. Use manual stop names; indoor maps, GPS tracking, and automatic route optimization are outside the MVP.

## Timing rules
Start travel when leaving one stop and stop it on arrival at the next. Track interruptions separately so an unexpected conversation does not silently become the normal travel estimate. Mark skipped tasks as unmeasured rather than zero minutes. Show a range based on recorded rehearsals when several exist, and let organizers choose their own contingency allowance.

## Validation plan
Recruit five organizers with access to their venue before a real event. Compare their original setup estimates with one walkthrough, then record actual event-day completion times. Continue if at least four identify a concrete planning change before the event and the revised total estimate is closer to actual completion than the original. Record rehearsal effort separately; simplify the workflow if median plan entry takes over ten minutes.

## Biggest risk
A quiet solo walkthrough may underestimate a crowded setup with multiple volunteers. Label observations with conditions such as solo, team, or venue partly occupied. Keep dependencies and parallel work in written notes for the pilot, and present the result as rehearsal evidence rather than an assured opening time.
