# App Idea of the Day: Sprout Grid
Date: 2026-12-19 (Japan)

## Concept
A simple visual notebook that maps a seed tray cell by cell, so home growers can remember what they sowed, see where seedlings emerged, and record which plugs they transplanted.

## Target users
Home gardeners starting several varieties in reusable seed trays on a windowsill or small greenhouse bench.

## Problem
Plant labels often identify only a row, while sowing dates and observations live in separate notes. Once a few plugs move or labels fade, growers lose the connection between a cell and its variety. A tray photograph captures appearance but does not preserve a usable record of each cell.

## Core workflow
1. Create a tray with a name, row count, column count, and a clearly marked top-left corner.
2. Select a group of cells, assign a variety, and record the sowing date.
3. Open the tray during a check and mark cells where a seedling has visibly emerged.
4. Mark plugs as transplanted or cleared, adding an optional destination note.
5. Review the completed tray before starting a fresh sowing cycle.

## MVP features
- Rectangular tray maps up to 12 rows by 12 columns, with labeled coordinates.
- Bulk cell selection for assigning varieties and recording observations.
- A dated activity log and undo for the most recent action.
- A summary of occupied, emerged, and transplanted cells.
- Local storage with a downloadable backup and restore.


## Tray and observation rules
Give each tray an orientation marker that the grower copies onto the physical tray. Always show coordinates such as A1 and B3; rotating the phone must not rotate the logical map. Confirm the tray name and selected coordinates before applying a bulk update, then offer undo.

Use explicit states: empty, sown, emerged, transplanted, and cleared. Transplanted and cleared cells retain their variety and dates in the current cycle. Reusing those cells starts a new cycle record instead of overwriting the old assignment. A cell can contain several seeds, but the MVP tracks the plug as one unit; a note can describe thinning or multiple seedlings.

Report "cells with observed emergence / cells sown" for a cycle, including cells later transplanted. Label this as cell emergence, not a seed germination percentage. Never mark a cell failed merely because time has passed. Let users record no emergence observed on a chosen date without guessing its cause.

## Build approach
Build a mobile-friendly web app with a tray grid, a short action panel, and an activity log. Store tray definitions, sowing cycles, cell assignments, and dated observations on the device. Use large touch targets and text or symbols alongside color. Keep accounts, cloud sync, image recognition, and growing advice outside the first release.


## Storage and recovery design
Use stable IDs for trays, cycles, cell assignments, and actions. An action records its time, affected coordinates, and previous and resulting values. Save each bulk action and its resulting cell states in one local database transaction so an interrupted save cannot update half a selection. Undo appends a compensating action; it does not silently erase the observation log.

Backups contain a schema version and all records as JSON. Restore first validates dimensions, IDs, and referenced assignments, then previews tray names and counts. Import as a separate collection by default, with no automatic merging or overwriting. Let users export a readable CSV of cell assignments and observations as well.

Local-only storage makes the first version usable without an account, but browser storage can be cleared. Show when the last backup was downloaded and offer a backup after finishing a cycle. Do not claim that a downloaded file has been stored safely elsewhere or that local data is synchronized between phones.

## Validation plan
Recruit eight home growers who are already starting a real tray; run a three-week pilot without prescribing sowing dates or plant care. Use these decision gates:

| Check | Method | Pass criterion |
| --- | --- | --- |
| Setup effort | Time tray creation and assignment of 24 occupied cells across three varieties | At least six growers finish within four minutes without facilitator help |
| Cell accuracy | Ask each grower to update five specified cells, including a bulk selection | At least 38 of 40 updates hit the intended cells; every mistaken update can be undone |
| Orientation | Revisit the same tray after physically turning it | At least seven growers identify A1 correctly using the physical marker |
| Repeat usefulness | Review dated records and conduct a short interview | At least six growers log observations on three separate days and identify five sampled cells without a second notebook |
| Recovery | Export, clear a test copy, and restore on another browser | All eight test collections preserve assignments, observations, and cycle summaries exactly |

Test reuse separately with a prepared tray: transplant one plug, clear another, and resow both. Confirm that earlier cycle records remain accessible and that summary denominators do not include the new sowing in the old cycle.

Record only task outcomes and voluntary feedback for the pilot. If setup or repeat-use gates fail, try a row-level map and repeat the relevant tasks before building cloud features. If errors mainly come from orientation, redesign the physical marker and tray header before expanding the pilot.

## Biggest risk
Recording observations may become more work than using physical labels. Keep bulk actions fast and test the app at the tray, with one hand holding a phone. The product should complement a durable orientation label rather than assume growers can recognize a rotated tray.
