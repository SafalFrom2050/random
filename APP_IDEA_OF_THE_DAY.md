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

## Scheduling rules
Require positive whole-minute task durations and nonnegative whole-minute travel and buffer values. All entered times belong to the chosen local date; reject a window that crosses midnight rather than silently interpreting it as the following day.

For each stop, calculate arrival after the previous departure plus its travel leg and buffer. If arrival precedes opening, add a visible waiting block. A stop fits only when its entire estimated task duration ends no later than closing. Show the size of any overrun and continue calculating later stops so the effect remains visible. Mark missing travel estimates as unresolved rather than assuming zero.

Reordering invalidates travel legs whose endpoints change. Keep unaffected legs and require new estimates for changed pairs before declaring the plan checked. Support keyboard-accessible move controls alongside dragging. Never silently drop a stop or change a user's opening interval to make a schedule fit.

## Build approach
Build a mobile web app with a compact stop list and a timeline view. Use deterministic calculations over user-entered times and keep plans on the device. Cache the app after its first load. Start with one local calendar day and one opening interval per stop. Live business hours, maps, route optimization, bookings, calendar sync, and accounts are outside the MVP.

## Progress and data design
Store plans, stops, and travel legs under stable IDs, with each leg keyed to its two endpoints or the starting point. Keep entered constraints separate from calculated blocks so a recalculation cannot overwrite opening times or estimates.

Before departure, allow changes to the start time. During the outing, let users mark a stop skipped or enter its actual completion time. Preserve completed stops and their actual times, then recalculate the remaining sequence from that point. A skipped stop changes the next travel endpoints and requires a new leg estimate. Earlier-than-planned completion may move later blocks earlier, but their opening windows still apply.

Persist each progress action and resulting plan revision together. Offer undo for the latest action and distinguish an unsaved draft from a saved plan. Export a readable text itinerary with the entered estimates and unresolved conflicts, plus a versioned JSON backup. Validate IDs, dates, and references on restore into a new plan. Local storage is not synchronization or a substitute for a backup.

## Validation plan
Ask eight people to plan a five-stop outing with a prepared set of time windows and travel estimates. Continue if at least six find a deliberately infeasible stop without help and revise the plan within three minutes. Invite them to try a real outing and assess whether the timeline helps them make a decision when delayed.

## Biggest risk
Precise-looking blocks may make rough estimates feel reliable. Label travel and task durations as estimates, show the buffer explicitly, and explain each conflict in plain language. The app evaluates supplied inputs; it does not verify opening hours or promise that an outing will finish on time.
