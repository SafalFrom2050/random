# App Idea of the Day: Sprite Parcel
Date: 2026-12-27 (Japan)

## Concept
A local sprite-sheet builder that arranges individual PNG sprites into a uniform grid and exports an atlas PNG with a simple JSON coordinate map.

## Target users
Solo developers making small 2D games who need a predictable sprite atlas without opening a full graphics editor or configuring an asset pipeline.

## Problem
Manually placing sprites and writing rectangle coordinates is tedious. A renamed file, inconsistent padding, or accidental image scaling can leave the game's sprite lookup pointing at the wrong pixels. Small projects often need a transparent, understandable export rather than sophisticated packing.

## Core workflow
1. Select PNG sprites and review their names, dimensions, and transparency.
2. Assign unique sprite names and choose cell padding and a column count.
3. Inspect the atlas preview and each sprite's bounding rectangle.
4. Resolve size or naming issues, then export the atlas PNG and JSON map together.
5. Import the pair into a game and use the map to select sprite regions.

## MVP features
- Up to 64 PNG sprites in a session.
- A uniform grid whose cell size fits the largest input.
- Reorder controls, duplicate-name checks, and transparent padding.
- An atlas preview with an optional grid and named sprite selection.
- ZIP download containing atlas.png, atlas.json, and a short format guide.

## Packing and format rules
Preserve each sprite's native dimensions and place it at the top-left of its cell's inner area. Do not trim transparent edges, rotate, rescale, or fill unused space. Make these choices visible before export.

Store explicit sequence order rather than sorting by filenames on every render. Reordering changes coordinates and regenerates both outputs from the same snapshot. Require unique, nonempty export names; never silently overwrite a repeated name.

Define x and y from the atlas's top-left corner, in integer pixels. Each sprite rectangle uses its original width and height and excludes padding. Include the atlas dimensions, format version, and sprite names in JSON. State that the format is a plain rectangle map; engine-specific importers are outside the first release.

## Build approach
Build a desktop web app that decodes local files and draws them onto a transparent canvas without uploading them. Keep editing metadata separate from source images. Bound the output to 4096 by 4096 pixels and the total decoded input to 16 million pixels; reject an oversized plan with a clear explanation before allocating the output canvas.

Calculate the layout first, then render the atlas and coordinate map from that immutable layout. Disable export while files are still decoding or have errors. Keep source files unchanged and treat the ZIP as generated output. Sessions stay in memory, so explain that closing the page discards the working arrangement. Automatic tight packing, animation playback, edge extrusion, engine integrations, and cloud storage are outside the MVP.

## Validation plan
Use fixture sprites with different dimensions, transparent borders, identical filenames, one-pixel marks, and non-Latin names. Check that every exported rectangle selects exactly the corresponding source pixels, no rectangles overlap, and all padding remains transparent. Verify deterministic output layout for the same ordered inputs and settings.

Ask six indie developers to build a 20-sprite atlas and use the JSON map in a small sample renderer. Continue if at least five complete import through a correct render within ten minutes without help and prefer the tool to their normal manual process. Require zero incorrect sprite rectangles across the fixture suite.

Test a rejected oversized layout and a failed image decode: neither may export a partial atlas or discard other loaded sprites. If users struggle with the coordinate map, improve the format guide and sample renderer before adding engine-specific formats.

## Biggest risk
A simple grid can waste texture space or be mistaken for a production-ready packing pipeline. Show the calculated atlas size and unused area before export so developers can judge the tradeoff. Validate convenience for small assets first; do not promise optimal packing or freedom from texture-filtering artifacts in every engine.
