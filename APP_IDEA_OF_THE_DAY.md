# App Idea of the Day: Ear Pair
Date: 2026-12-07 (Japan)

## Concept
A small desktop web tool that hides audio filenames while musicians compare two versions of their own recording.

## Target users
Home musicians choosing between two mixes, instrument tones, or edits of the same passage.

## Problem
A filename like “final improved” can influence a choice before listening. Switching between media players also makes it hard to compare the same musical moment consistently.

## Core workflow
1. Load two local recordings of the same passage.
2. Set a shared listening region and check their alignment.
3. Listen under hidden labels, choose a preference, and add a short reason.
4. Reveal the source names and export the comparison notes.

## MVP features
- Local two-file import with waveform previews.
- Shared playback position and loop region.
- Hidden labels and explicit preference or no-preference responses.
- Reveal view and exportable result summary.

## Build approach
Build a desktop browser app using local file inputs and in-memory audio buffers. Keep audio processing and playback on the device. Start with short PCM WAV clips and stereo headphone listening; accounts and online collaboration are outside the MVP.

## Validation plan
Recruit eight home musicians to compare pairs of their own short mixes. Observe setup effort and whether they can make a decision without accidentally revealing filenames.

## Biggest risk
Loudness or timing differences can dominate the comparison. Make alignment and level checks part of setup and describe results as personal listening preferences, not objective measures of mix quality.

## Listening workflow
Limit each file to 60 seconds for the first release. Let the listener adjust a manual timing offset while filenames are still visible, then choose a region present in both clips. Use a common playback clock so switching sources preserves the musical position. Apply a short crossfade when switching to reduce clicks, and offer restart-from-region-start for passages where a crossfade could obscure an edit. Once a trial begins, lock the region, offset, and gains until it ends.

## Blind-test rules
Randomize the mapping of source files to A and B for each new trial and keep that mapping fixed throughout the trial. Hide filenames and file metadata during listening; waveform setup happens before the blind phase. Allow unlimited switching and three answers: A preferred, B preferred, or no clear preference. Reveal only after the answer is saved, and record both the mapping and the answer in the export. Repeating a trial creates a new record; it does not replace an earlier answer. This is a preference exercise, not an ABX identification test or a statistical significance claim.

## Levels, files, and recovery
Provide separate gain trims during setup, with a linked master output control during listening. Ask listeners to compare perceived levels using the same passage; defer automatic loudness matching until it can be evaluated separately. Reject unsupported channel counts, undecodable files, and files over the duration limit with a clear message. Clear the trial when either source changes so an old response cannot be attached to new audio. Keep audio in memory, explain that reloading requires reselecting the files, and allow result export before closing. Do not include audio or absolute local file paths in the export.

## Pilot decision
Give each participant one observed comparison, then two independent comparisons using different pairs. Continue if at least six of eight can align, trim, and start a trial within three minutes without assistance, all saved responses reveal the correct source mapping, and at least six choose to use the tool again for a real mix decision. Include an identical-file pair as a diagnostic for interface confusion, not a test of the participant's hearing. Record clicks, playback drift, and filename leaks as defects to fix before expanding the pilot. Report no-preference answers without treating them as failures or forcing a winner.
