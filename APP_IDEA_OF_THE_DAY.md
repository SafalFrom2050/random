# App Idea of the Day: Scale Sheet
Date: 2026-12-15 (Japan)

## Concept
A local tool that splits a large craft template across ordinary printer paper, with overlap guides and a test ruler to help assemble it at the intended size.

## Target users
Home crafters making full-size paper templates for felt shapes, cardboard props, or decorative lettering.

## Problem
A printer's fit-to-page setting can quietly shrink a template. Manually dividing a large image also makes alignment difficult and can leave gaps between sheets.

## Core workflow
1. Open a PNG or JPEG template and enter its intended physical width or height.
2. Choose paper size, printable margins, and overlap.
3. Print a calibration page and measure its ruler.
4. Export numbered tiles, print at actual size, and assemble using shared alignment marks.

## MVP features
- Explicit physical-size input with aspect-ratio preservation.
- A4 and Letter page layouts with editable printer margins.
- Numbered tiles, overlap marks, and an assembly overview.
- Separate calibration page and client-side PDF export.

## Build approach
Build a desktop browser app with local image input, canvas previews, and PDF generation on the device. Calculate layouts in millimeters and preserve the requested physical scale in the PDF. Start with raster images up to 20 megapixels and exports up to 25 pages. Leave vector editing and direct printer control outside the MVP.

## Tiling rules
Use the printable area after margins as each tile's content area. Adjacent tiles repeat the selected overlap rather than stretching or rescaling the image. Require overlap to be smaller than both printable dimensions and show the resulting sheet count before export. Print row-column identifiers and crop guides in the margin, with alignment crosses at corresponding positions in the overlap. Include the intended finished dimensions on the assembly overview.

## Scale check
The calibration page includes horizontal and vertical 100 mm rulers. Ask the user to verify both on paper and confirm that the print dialog used actual size, without fit-to-page scaling. If either ruler measures incorrectly, explain that the print settings need correction before printing the full template. Keep the printed ruler in the final pack as a check; the app cannot verify a physical print automatically.

## Validation plan
Recruit eight crafters to print and assemble a six-page template containing known horizontal and vertical reference distances. Continue if at least six complete it within 15 minutes without help and both measured reference distances are within 2 mm over 300 mm. Record paper trimming, printer scaling, and layout defects separately. Check every exported page's dimensions and alignment coordinates against the source layout before expanding the pilot.

## Biggest risk
Printer margins and driver scaling can spoil an otherwise correct PDF. Make the calibration step quick and prominent, show editable margins, and ask users to inspect a test print before committing to a large pack.
