# App Idea of the Day: String Scout
Date: 2026-12-25 (Japan)

## Concept
A local translation-file checker that compares a source JSON file with target locales and highlights missing keys, unexpected keys, and mismatched named placeholders before strings reach an app.

## Target users
Solo developers and small product teams maintaining a few languages in simple JSON translation dictionaries.

## Problem
A translated sentence can look correct while omitting a required placeholder or using a misspelled key. Reviewing raw file diffs makes these structural mistakes hard to spot, especially when unrelated wording changes create noise.

## Core workflow
1. Select one source dictionary and one or more target files.
2. Review which files and format the checker will use.
3. Inspect issues grouped by locale, key, and severity.
4. Edit target values alongside the source text and rerun checks.
5. Download corrected dictionaries and a report without changing the original files.

## MVP features
- Flat JSON dictionaries containing string values only.
- Missing-key, extra-key, empty-value, and placeholder checks.
- A source-and-target comparison editor with issue navigation.
- A declared, limited named-placeholder syntax.
- Corrected JSON downloads and a readable issue report.

## Build approach
Build a desktop web app that reads selected files locally without uploading them. Keep imported originals immutable and maintain edits in a separate working copy. Run a deterministic parser and checker after each edit, with explicit file-size limits. Start with one source and up to ten targets, each no larger than 1 MB. Nested dictionaries, plural rules, markup validation, automatic translation, repository access, and CI integration are outside the MVP.

## Validation plan
Ask six developers to review prepared dictionaries with seeded defects and then try one compatible file from their own project. Continue if at least five fix all seeded structural errors without help and complete the review faster than their normal manual process. Require every exported dictionary to parse and preserve all unedited values.

## Biggest risk
A narrow checker may be mistaken for complete localization validation. State the supported syntax before import and label the result "No issues found by these checks." The tool cannot establish translation quality, runtime compatibility with an arbitrary library, or correct plural behavior.
