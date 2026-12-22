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

## Validation plan
Recruit six film photographers for a simulated ten-shot session, then invite them to log one real roll each. Continue if at least five save a shot in under ten seconds after setup, can correct an incorrect frame number without losing notes, and choose to log a second roll. Evaluate note usefulness after scans arrive, without promising a fixed development turnaround.

## Biggest risk
The logging habit may disrupt photography and still produce unreliable frame matches. Make all exposure fields optional, keep the camera counter visible in the form, and require manual review before linking scan filenames. A suggested next frame is a convenience, not evidence that a photograph was taken.
