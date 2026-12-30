# App Idea of the Day: Errand Blocks
Date: 2026-12-31 (Japan)

## Concept
A small day planner that places errands on a timeline and highlights when a chosen sequence no longer fits the opening windows, task durations, and travel estimates entered by the user.

## Target users
People trying to complete three to eight local errands in a limited part of the day, especially when one stop has a narrow collection or service window.

## Problem
A simple checklist does not show that a stop will close before the user reaches it. A calendar can hold appointments but makes it cumbersome to repeatedly move a chain of short tasks and travel buffers as plans change.

## Core workflow
1. Choose a date, starting time, and latest finish time.
2. Add errands with an expected duration and an optional opening interval.
3. Arrange the stops and enter travel time for each leg.
4. Inspect the timeline for waiting, closing-time conflicts, and finish-time overrun.
5. During the outing, record actual progress and recalculate the remaining plan.

## MVP features
- A single-day timeline for up to eight errands.
- Manual task durations, travel legs, and optional opening intervals.
- Explicit waiting blocks and conflict explanations.
- Reorder controls and recalculation from actual completion times.
- Local saved plans and readable plan export.

## Build approach
Build a mobile web app with a compact stop list and a timeline view. Use deterministic calculations over user-entered times and keep plans on the device. Cache the app after its first load. Start with one local calendar day and one opening interval per stop. Live business hours, maps, route optimization, bookings, calendar sync, and accounts are outside the MVP.

## Validation plan
Ask eight people to plan a five-stop outing with a prepared set of time windows and travel estimates. Continue if at least six find a deliberately infeasible stop without help and revise the plan within three minutes. Invite them to try a real outing and assess whether the timeline helps them make a decision when delayed.

## Biggest risk
Precise-looking blocks may make rough estimates feel reliable. Label travel and task durations as estimates, show the buffer explicitly, and explain each conflict in plain language. The app evaluates supplied inputs; it does not verify opening hours or promise that an outing will finish on time.
