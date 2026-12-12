# App Idea of the Day: Crop Compass
Date: 2026-12-13 (Japan)

## Concept
A local image tool that previews several output shapes at once and flags crops that cut through content the creator wants to preserve.

## Target users
Small-event organizers and independent creators adapting one image for posters, thumbnails, and banners.

## Problem
A good square composition may lose the event date or a person's face when cropped into a wide banner. Checking each output separately makes these mistakes easy to miss.

## Core workflow
1. Open a local image and enter the desired output dimensions.
2. Draw a few rectangles around essential content, such as a title or subject.
3. Adjust each crop while reviewing the outputs side by side.
4. Resolve warnings, then export named images and a reusable project file.

## MVP features
- User-defined output sizes and simultaneous crop previews.
- Manually marked essential regions.
- Full, partial, or excluded region indicators for each crop.
- Individual crop positioning, export preview, and project backup.

## Build approach
Build a desktop browser app using local file input, canvas previews, and client-side image export. Store crop and region coordinates relative to the source image. Start with PNG and JPEG, a maximum decoded size of 20 megapixels, and up to six outputs per project. Keep the source on the device and require reselecting it when reopening a saved project.

## Crop rules
Each output uses a crop with the requested aspect ratio, without stretching the source. A crop passes the region check only when every essential rectangle is fully inside it. If the marked content cannot fit at a requested ratio, explain the conflict and let the creator change the crop, revise the essential regions, or remove that output. Never silently shrink or hide a marked region. Show an enlargement warning when the requested output needs more pixels than its crop contains; export still requires an explicit choice.

## MVP scope
Use custom dimensions rather than claims about current social-platform requirements. Leave automatic face detection, text recognition, background generation, and image retouching outside the first release. Region checks validate geometry, not whether a composition looks good.

## Validation plan
Recruit eight creators with an original image containing a subject and a text element. Ask them to prepare square, portrait, and wide outputs using their usual method, then a comparable image with Crop Compass. Continue if at least six reduce preparation time by 25% and preserve every marked essential region in all accepted outputs. Inspect actual exported files against the preview and requested dimensions; any mismatch blocks release until fixed. Record cases where the requested crops were impossible separately from user mistakes.

## Biggest risk
Rectangles may give false confidence when the image has awkward composition or text near an edge. Keep the visual previews prominent, let users add their own padding around important regions, and require a final human review of each output before export.
