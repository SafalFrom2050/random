# App Idea of the Day: Echo Gap
Date: 2026-12-22 (Japan)

## Concept
A personal audio practice player that repeats a selected phrase, leaves a configurable silence for the learner to speak, and then plays the phrase again.

## Target users
Intermediate language learners practicing pronunciation and listening with audio files they already have permission to use.

## Problem
A normal music player makes it awkward to replay a short phrase and pause long enough to imitate it. Learners keep dragging a tiny seek bar, lose the exact phrase boundaries, and interrupt their practice to manage playback.

## Core workflow
1. Open a local audio file and listen for a useful phrase.
2. Mark its start and end, then preview the selection.
3. Choose a speaking gap and repetition count.
4. Practice hands-free through the listen–speak cycle.
5. Save the phrase bookmark with an optional text note for another session.

## MVP features
- Local audio playback with start and end markers.
- Fine boundary adjustments and a phrase preview.
- Configurable speaking gap and finite repeat count.
- Saved bookmarks grouped by audio file.
- Visible listening, speaking, and paused states, with keyboard controls.

## Loop and interruption rules
Require a selection of 0.5–30 seconds wholly inside the file. Provide 0.1-second boundary nudges, a reset action, and a preview that plays once without entering practice mode. Edits during practice pause the cycle and require a new start.

Offer a speaking gap of 1–20 seconds and 1–20 repetitions. Count a repetition only after the phrase and its following gap finish. Show "Listen 2 of 5" or "Speak 2 of 5" as text, with an optional quiet transition cue disabled by default. Pausing preserves the completed count; resuming restarts the current repetition from the phrase beginning.

Stop playback when the page is hidden and return visibly paused. Do not promise background practice in the first release. A seek outside the selection also pauses practice rather than unexpectedly jumping back into a loop.

## Build approach
Build a desktop-first web app with a simple timeline, large practice controls, and a bookmark list. Play user-selected local files without uploading them. Save bookmark metadata on the device and provide an export. Start with normal-speed playback; transcription, translation, scoring, microphone recording, streaming links, and accounts are outside the MVP.

## Playback and file recovery design
Use a small state machine for ready, listening, speaking gap, paused, and complete. Prefer decoded audio scheduled against the audio clock for phrase boundaries and gaps. Set an initial input limit of 25 MB and ten minutes, and reject a decoded file above a documented memory budget with an actionable message. Do not silently fall back to imprecise looping after a decode failure.

Keep the source file in memory only for the open session. Store bookmark IDs, file metadata, boundaries, notes, and practice settings in a local database. On reopening, ask the learner to select the source file again. Compare name, byte size, and duration as a reconnection hint, then require a phrase preview; those properties cannot prove that two recordings are identical.

Export a versioned JSON bookmark backup. Validate times and settings on restore and import into a separate collection. A backup contains notes and timing data, not the recording. Show this distinction beside export and explain that clearing browser storage removes saved bookmarks unless backed up.

## Validation plan
Ask eight learners to create three phrase loops each and practice for ten minutes. Proceed if at least six set up their first usable loop within two minutes without help, and at least six choose the prototype over their usual player for a second session.

## Biggest risk
Setting phrase boundaries may demand more effort than the repetition saves. Prioritize fast adjustment and immediate preview. The app should help learners repeat audio they choose; it should not claim to assess pronunciation or prove learning gains.
