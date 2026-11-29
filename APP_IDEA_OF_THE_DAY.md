# App Idea of the Day: Print Proof
Date: 2026-11-30 (Japan)

## Concept
A notebook for home artists to record printer settings beside a physical test print, so they can repeat a good result.

## Target users
Illustrators and hobby photographers making small prints with a home inkjet printer.

## Problem
A print looks right after several attempts, but the successful paper choice, driver settings, and source-file version are forgotten. Next time, the artist repeats the same expensive experiments.

## Core workflow
1. Create a test session with a source-file label, printer, and paper.
2. Record the settings manually or attach a screenshot.
3. Print a short test ID and write it on the back of the physical sample.
4. Rate the result after drying and pin the preferred test as a reference.

## MVP features
- Test cards with paper, quality, scaling, and color-handling notes.
- Settings screenshots and physical sample IDs.
- Side-by-side notes across tests in one session.
- Pinned reference and offline export.

## Build approach
Build a Flutter app with SQLite and local screenshot storage. Generate short unique test IDs within each notebook. Start with manual entry and one device; leave printer control and driver integration outside the MVP.

## Validation plan
Recruit six home artists for two print sessions each. Observe their usual process first, then test whether saved reference cards reduce time spent recovering settings for a repeat print.

## Biggest risk
A saved recipe may fail when ink, paper, source files, or driver behavior changes. Show the full recorded context and let users mark a reference as needing a fresh test rather than presenting it as a guaranteed match.
