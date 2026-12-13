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

## Matching rules
Require a nonempty, unique key before classifying a record. Put duplicate-key and missing-key rows in an unresolved view rather than pairing them arbitrarily or reporting them as removed. Treat identifiers as text so “0012” remains distinct from “12.” Let users explicitly opt into trimming whitespace for selected fields, with raw values always visible. Missing columns require a confirmed mapping or exclusion; they are not equivalent to blank cells. Ignore row order, but preserve original row numbers as references in the report. A parsing error stops comparison instead of silently dropping the affected row.

## Report and pilot decision
Export a standalone HTML report with escaped cell text, source filenames, selected key columns, field mappings, normalization settings, and unresolved counts. Do not interpret imported values as markup or formulas. Keep uploads and external data services outside the MVP; explain that refreshing requires reselecting the two files.

Include reordered rows, leading-zero keys, quoted commas, multiline fields, duplicate keys, a missing column, and planted value edits in the pilot fixture set. Continue if at least seven of eight users identify every planted meaningful change and recognize all unresolved records within ten minutes without assistance. Compare report contents with the known expected differences; any silent row loss or ambiguous match presented as certain blocks release until fixed. Track setup time separately from review time to determine whether column mapping needs simplification.
