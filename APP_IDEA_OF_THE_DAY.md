# App Idea of the Day: Retake List
Date: 2026-12-11 (Japan)

## Concept
A local video-review tool that turns a creator's rough footage into a timestamped list of fixes, pickups, and moments worth keeping.

## Target users
Solo creators reviewing short tutorials, craft demonstrations, or product walkthroughs before editing.

## Problem
Notes such as “redo the explanation near the middle” are hard to act on later. Switching between a video player and a text document interrupts review and often loses the exact moment that needs work.

## Core workflow
1. Open a local video file and give the review a recognizable source label.
2. Pause at a moment and add a keep, cut, or retake marker.
3. Add an optional end time and a concrete action such as “show the connector close-up.”
4. Export a sorted checklist to use during editing or a pickup recording session.

## MVP features
- Local video playback with keyboard shortcuts.
- Timestamped markers and optional time ranges.
- Filters for keep, cut, and retake notes.
- CSV and readable Markdown exports.

## Build approach
Build a desktop browser app using a local file input and native video playback. Store review metadata in browser storage and export a JSON project backup. Keep video on the device; explain that reopening a review requires selecting the source file again. Start with browser-playable MP4 files and clips under 20 minutes.

## Validation plan
Recruit eight solo creators to review their own rough footage. Compare the time needed to locate and act on notes from their normal method with notes created in Retake List.

## Biggest risk
Creators may expect markers to transfer directly into every video editor. Make the first release a clear review checklist with portable text exports, and validate its usefulness before building editor-specific integrations.

## Timecode rules and pilot decision
Store marker positions as seconds from the source video's start and show hours, minutes, seconds, and milliseconds. These are playback timestamps, not frame-accurate editing timecodes. Validate that range ends follow starts and fall within the loaded duration. If a reselected source has a different filename or duration, require the creator to confirm it and flag existing markers for review; never silently shift notes onto a newly trimmed file. Export the source label and duration with every checklist, omitting absolute local paths.

Have each participant create at least six actionable notes, then return after a day to locate the referenced moments. Continue if at least six of eight locate and explain the intended action for five of their six notes without rewatching the full clip, and median note entry takes under 15 seconds. Compare retrieval time against their baseline notes, count missing or ambiguous references separately, and inspect exported timestamps against playback. Any systematic timestamp offset must be fixed before expanding the pilot.
