# App Idea of the Day: Type Trial
Date: 2026-12-17 (Japan)

## Concept
A local typography workbench that compares fonts using the actual headings, labels, and paragraphs a designer needs to fit.

## Target users
Independent designers and frontend developers selecting typography for a small website or app prototype.

## Problem
A font specimen may look attractive while the real product title wraps awkwardly or a button label becomes too wide. Testing each candidate in a separate mockup makes comparisons slow and inconsistent.

## Core workflow
1. Paste a small set of real text samples and define preview widths.
2. Load candidate font files from the device.
3. Compare the samples under shared size, spacing, and line-height settings.
4. Save preferred combinations and export a specimen with the chosen settings.

## MVP features
- Local font loading and editable text samples.
- Side-by-side cards at user-defined widths.
- Shared controls with explicit per-candidate overrides.
- Wrapping and overflow indicators plus a project export.

## Build approach
Build a desktop browser app using local file inputs and browser font rendering. Keep fonts and text on the device. Start with static WOFF2 and TTF files, up to four candidates, and a small set of text blocks. Variable-font axis controls, online font search, and automatic font recommendations are outside the MVP.

## Validation plan
Recruit eight designers or developers selecting type for a real prototype. Compare their usual mockup workflow with Type Trial for identifying unsuitable candidates and recording a preferred setup.

## Biggest risk
A controlled specimen may be mistaken for a faithful preview of every device or application. Label previews with their rendering context and ask users to confirm the chosen type in the actual product before adopting it.

## Comparison rules
Wait for each font to finish loading before measuring or displaying layout results; a failed font gets an error card rather than an unlabeled fallback preview. Keep sample text, container width, font size, and spacing identical across candidates until an override is explicitly enabled. Show each override beside its card and include it in exports. Mark horizontal overflow and display line counts, but do not rank fonts by compactness. Provide user-selected sample characters for manual glyph inspection; successful file loading does not establish complete language coverage or readability.
