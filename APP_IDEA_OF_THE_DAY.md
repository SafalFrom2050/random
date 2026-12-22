# App Idea of the Day: Roll Recall
Date: 2026-12-23 (Japan)

## Concept
A pocket notebook for film photographers that records exposure settings and short notes against a named roll and frame number, then exports an ordered reference when the scans come back.

## Target users
Hobby photographers using manual 35 mm cameras who want to compare their shooting decisions with the resulting photographs.

## Problem
A developed image does not carry the photographer's handwritten shutter speed, aperture, or intent. Loose notes can lose their connection to the roll, and an incorrectly advanced frame number can shift every later entry. A useful log must be fast enough to use between shots without pretending it knows what happened inside the camera.

## Core workflow
1. Create a roll with a short physical label, camera, film stock, and chosen shooting ISO.
2. Enter the camera's displayed frame number.
3. Record optional shutter speed, aperture, lens, and a short scene or intent note.
4. Review the roll before marking it finished and sent for development.
5. When scans return, inspect the ordered entries and add scan filenames manually where useful.

## MVP features
- Named rolls with camera and film details.
- A quick shot form with reusable settings from the previous entry.
- Editable frame numbers and explicit missing-value labels.
- Roll states: loaded, finished, sent, and returned.
- Searchable shot notes and CSV export for comparing notes with scans.

## Build approach
Build a mobile web app with a roll list, a large quick-entry form, and a chronological shot log. Cache the app for use after its first online load and save each entry in a local database. Offer a versioned JSON backup alongside the readable CSV export. Keep camera connections, image import, automatic exposure advice, cloud sync, and accounts outside the first release.

## Frame numbering and correction rules
Use a stable entry ID separate from the frame number. Suggest the previous number plus one after saving, but label it as a suggestion and let the photographer change it before the next save. Do not create an entry merely because the counter changes, and do not close a roll automatically at frame 24 or 36.

Allow repeated frame numbers with a visible warning and a confirmation; a multiple exposure or a deliberately duplicated note may be legitimate. Mark a number unknown when the photographer cannot verify it. Never silently shift later numbers after correcting an earlier entry. Offer a separate bulk renumber preview showing every affected entry, with cancel and undo.

Copy only selected exposure settings into the next draft. Show copied values as unconfirmed until the user accepts or changes them; an empty value must remain unknown rather than defaulting to a guessed setting. Roll status changes preserve the full shot log, and returned rolls remain editable for corrections and scan filenames.

## Storage and recovery
Store rolls, entries, and correction history under stable IDs. Save each entry or bulk correction atomically so reopening after an interruption cannot leave half a renumber operation applied. Keep a draft after an accidental page close, but show it separately from saved shots.

A backup includes roll metadata, notes, settings, and correction history, with a schema version. Validate references on restore and import into a separate collection rather than merging by roll name. CSV export includes stable entry IDs and explicitly blank unknown fields. Explain that exports contain no scan images and that local browser data needs a backup before changing devices.

## Validation plan
Run the simulated session with six photographers, using a script that includes a skipped frame, a repeated frame number, an unknown number, a copied aperture that needs changing, and a late numbering correction.

| Check | Method | Pass criterion |
| --- | --- | --- |
| Entry speed | Time routine entries after the first two practice saves | At least five photographers have a median save time below ten seconds |
| Numbering clarity | Review saved entries against the scripted camera counters | Every ambiguity is visible; no silent overwrites or automatic shifts |
| Correction | Preview and undo a bulk renumber operation | All six recover the original numbers and notes without help |
| Offline recovery | Disconnect after initial setup, save entries, and reopen | All saved entries survive; unfinished drafts are clearly separate |
| Backup | Restore a test export into another browser | All roll details, settings, notes, IDs, and corrections match |

Then let each photographer log a real roll. After scans arrive, ask them to associate five chosen scan filenames with their entries and describe any uncertain matches. Continue if at least five can make all five matches without a one-frame shift and at least four choose to log a second roll. Never treat an uncertain scan association as confirmed automatically.

Collect task times, error counts, and voluntary feedback; participants can keep scene notes and images private. If speed fails, reduce the quick-entry form before adding features. If frame matching fails, revise counter confirmation and correction tools before expanding beyond manual 35 mm workflows.

## Biggest risk
The logging habit may disrupt photography and still produce unreliable frame matches. Make all exposure fields optional, keep the camera counter visible in the form, and require manual review before linking scan filenames. A suggested next frame is a convenience, not evidence that a photograph was taken.
