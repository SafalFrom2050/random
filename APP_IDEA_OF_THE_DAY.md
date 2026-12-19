# App Idea of the Day: Wall Words
Date: 2026-12-20 (Japan)

## Concept
A small exhibition label maker that turns a list of artworks into consistent printable wall labels, with a matching installation checklist so volunteers can place each label beside the correct piece.

## Target users
Volunteer organizers of community art shows, student exhibitions, and small studio open days with roughly 10–80 works.

## Problem
Artwork details arrive in different formats. Organizers copy them into individual text boxes, miss a title or artist, and then struggle to match a pile of printed labels to the pieces on installation day. Late corrections can leave old and new labels mixed together.

## Core workflow
1. Create an exhibition and choose a paper size and label template.
2. Enter each artwork's artist names, title, year, medium, and optional display note.
3. Review missing information and inspect a preview of every label.
4. Freeze a print edition and download its label sheets and installation checklist.
5. Match each label to its artwork using a short work ID, then tick it off on the checklist.

## MVP features
- Manual entry and CSV import with a review step.
- One restrained label template with adjustable type size and label dimensions.
- Missing-field checks and visible overflow warnings.
- Printable label sheets and a checklist using the same work IDs.
- Saved print editions so corrections can be traced to a specific output.

## Review and installation rules
Assign a stable short ID such as W012 when a work is created; never derive it from its current row number. Reordering or removing other works must not change that ID. Show the ID on the label in small type and prominently on the checklist; the organizer also attaches it temporarily to the back of the work or its packing.

Require at least one artist name and a title. Allow an explicitly entered "Untitled" title, while an empty title remains an unresolved issue. Year and medium may be omitted deliberately. Preserve multiple artist names and entered punctuation; do not silently shorten names to fit. A sale price is outside the first template.

Before freezing an edition, show every unresolved field and overflowing label. Block export until the organizer supplies, deliberately omits where permitted, or corrects each affected value. Changing a frozen work creates a draft for the next edition. Mark earlier editions as superseded without changing their contents. On a new edition, list changed work IDs and the sheets that now contain them; advise replacing the old printed sheet set rather than mixing editions.

## Build approach
Build a desktop-first web app with an artwork table, a label preview, and a print view. Keep exhibition records in local browser storage and offer a backup download. Generate output from an immutable print-edition snapshot rather than from the live editing form. Begin with one language per exhibition; accounts, payments, artwork sales, translation, and QR destinations are outside the MVP.

## Validation plan
Ask six small-show organizers to prepare a sample exhibition of 20 works and match printed labels to a mock installation. Continue if at least five finish without facilitator help, all seeded missing required fields are caught, and no label is assigned to the wrong work. Include a late title correction to see whether they can identify which sheet needs reprinting.

## Biggest risk
A polished preview may encourage organizers to trust inaccurate source details. Require a deliberate content review before freezing an edition, keep unknown values visible, and make it easy to send a plain-text proof to the artist for checking. The app cannot verify authorship or whether an artwork description is correct.
