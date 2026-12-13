# App Idea of the Day: List Delta
Date: 2026-12-14 (Japan)

## Concept
A local browser tool that compares two CSV exports and produces a readable report of added, removed, and changed records.

## Target users
Small teams maintaining product, equipment, or membership lists who receive periodic exports but do not want to build spreadsheet comparison formulas.

## Problem
Two files can look different simply because their rows moved. A manual comparison can miss a changed field or mistakenly treat a duplicate record as a deletion.

## Core workflow
1. Open an earlier CSV and a later CSV.
2. Preview parsing and select the column that identifies each record.
3. Resolve duplicate or missing identifiers and choose fields to compare.
4. Review changes and export a report with the comparison settings.

## MVP features
- Delimiter and header preview for two local files.
- User-selected record key and column mapping.
- Added, removed, changed, and unchanged record views.
- Cell-level differences and downloadable report.

## Build approach
Build a desktop browser app that parses files on the device and keeps source data in memory. Start with UTF-8 CSV files up to 10 MB each and one key column per file. Use an indexed key comparison rather than relying on row position. Keep source files unchanged.

## Validation plan
Recruit eight people who regularly compare operational lists. Give them representative files with known edits and compare accuracy and active work time against their usual spreadsheet method.

## Biggest risk
A convenient normalization rule can hide a meaningful change, such as a leading zero in an identifier. Preserve raw values and show comparison settings prominently; default to exact text comparison.
