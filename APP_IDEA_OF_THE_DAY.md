# App Idea of the Day: Talk Trim
Date: 2026-12-09 (Japan)

## Concept
A rehearsal timer that shows speakers which sections of a short presentation consume their time, helping them decide what to cut before the real talk.

## Target users
People preparing five- to fifteen-minute meetup talks, project demos, or classroom presentations.

## Problem
A stopwatch reveals that a talk is too long but not where the time went. Speakers often rush the ending instead of identifying an explanation or demo that needs shortening.

## Core workflow
1. Create a short outline with section names and a total speaking-time budget.
2. Rehearse, tapping a large button when moving to the next section.
3. Review elapsed time per section alongside the speaker's intended allocation.
4. Add a cut or simplification note and rehearse again.

## MVP features
- Named sections with optional target durations.
- Large next-section control and keyboard shortcut.
- Paused and interrupted rehearsal states.
- Side-by-side rehearsal timing and exportable notes.

## Build approach
Build a desktop browser app with local project storage and a monotonic elapsed timer. Save completed section intervals on every transition. Keep the first release independent of slide software, microphones, and screen recording.

## Validation plan
Recruit eight speakers preparing a real short talk. Compare their first rehearsal with a later one after reviewing the section breakdown, asking them to identify specific edits they made.

## Biggest risk
Managing the timer may distract the speaker or distort the rehearsal. Use a single keyboard action for section changes and test whether a few broad sections are more useful than timing every slide.

## Timing rules
Separate the total speaking budget from any audience-question allowance. Show unallocated time when section targets do not fill the budget, and flag targets that exceed it. Pausing excludes an interruption from speaking time while retaining it as a separate interval. Revisiting a section adds another interval to that section rather than overwriting its first visit. Allow a speaker to correct an accidental section boundary after rehearsal, marking the correction in the result. If the page reloads during a run, retain saved intervals and mark the unfinished interval unknown instead of inventing its duration.

## Pilot decision
Observe one stopwatch-only rehearsal, then let each speaker use Talk Trim for two runs. Record missed boundary taps and time spent operating the tool separately from speaking. Advance if at least six of eight identify and make a concrete edit from the breakdown, finish their final run within their chosen budget without omitting their stated key message, and rate the controls unobtrusive. Have a reviewer check that the key message was retained rather than relying on duration alone. If more than 10% of section transitions need correction, simplify the controls before adding slide integration. Keep all outline text and rehearsal notes local unless the speaker exports them.
