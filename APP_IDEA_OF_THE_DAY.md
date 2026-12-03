# App Idea of the Day: Cut Ledger
Date: 2026-12-04 (Japan)

## Concept
A visual inventory of fabric remnants that helps home sewists check whether a leftover piece could suit a small project before buying more fabric.

## Target users
Home sewists making pouches, linings, patches, and other small accessories from leftover fabric.

## Problem
Remnants get folded into piles without useful dimensions. A promising fabric may be too narrow, have a large cutout, or already be reserved for another project, so a photo alone is not enough to plan with.

## Core workflow
1. Give a remnant a short label and record its storage spot.
2. Photograph it laid flat and enter usable dimensions, grain direction, and any cutouts.
3. Search by project needs and mark a candidate as reserved.
4. After cutting, update the remaining usable pieces or mark the remnant used up.

## MVP features
- Fabric cards with photos, material notes, and storage labels.
- Manual dimensions and cutout notes.
- Filters for minimum width, length, and material.
- Available, reserved, and used-up states with printable labels.

## Build approach
Build an offline Flutter app with SQLite and local compressed photos. Store dimensions in millimeters and convert for display. Use stable remnant IDs; splitting a remnant creates linked child records so the original piece is not accidentally counted twice. Begin with manual entry and simple rectangular usable areas rather than automatic image measurement or nesting.

## Matching rules
A minimum-size filter produces candidates, not a guaranteed cutting layout. Keep unknown measurements distinct from zero. Show grain direction, stretch notes, and irregular edges beside dimensions, and ask the user to verify the actual pattern pieces before reserving fabric. Record seam allowance in the project requirement rather than silently adding a guessed amount.

## Validation plan
Recruit eight sewists with at least ten remnants each. Time three searches with their current storage method, then comparable searches after cataloging. Continue if at least six reduce median search time by 30%, correctly reject unsuitable candidates in an observed pattern check, and choose to update a remnant after cutting. Measure cataloging time separately; simplify entry if its median exceeds one minute per remnant.

## Biggest risk
Maintaining exact shapes after every cut may cost more effort than the catalog saves. Let users record a conservative usable rectangle and a quick note, and make “needs remeasure” visible after cutting instead of retaining stale dimensions as trustworthy.
