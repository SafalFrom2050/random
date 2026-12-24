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

## Format and placeholder contract
Accept only a top-level JSON object whose keys and values are strings. Reject duplicate keys, nested values, invalid JSON, and empty keys with an actionable location where available. Never flatten unsupported input or silently keep the last duplicate.

Recognize placeholders such as {name} and {item_count}, using ASCII letters or an underscore first, followed by letters, digits, or underscores. Double braces represent literal braces: {{name}} is text, not a placeholder. Flag unmatched braces and unsupported expressions for review rather than guessing another template language. Show parsed tokens beside each value so users can confirm that this contract matches their files.

Compare placeholder sets: a missing or unexpected name is an error; reordering is allowed. A different repetition count is an advisory because wording may legitimately repeat a value. A key present in the source but absent from a target is an error; an extra target key is a warning and is retained. Treat a blank target value as a warning unless the source is also blank.

## Editing and export safeguards
Give each imported file a unique session ID and ask users to assign a locale label when filenames collide. Keep the source read-only. Do not create missing translations automatically, delete extra keys, or replace blank strings with source wording.

Before download, show unresolved errors and require their correction for the corrected-dictionary export; issue reports remain available at any time. Validate the generated JSON again and verify the key set and every unedited string against the imported working copy. Preserve target key order where possible, while explaining that whitespace and escape formatting may change. Export filenames must be distinct from one another.

The first version keeps working copies in memory. Warn before discarding unsaved edits, offer report and dictionary downloads, and state clearly that closing the session loses unfinished work. Avoid silently saving private product strings to persistent browser storage.

## Validation plan
Prepare fixtures containing duplicate keys, nested objects, malformed JSON, empty values, extra and missing keys, reordered placeholders, repeated tokens, escaped braces, non-Latin text, and strings containing newlines and quotes.

| Check | Method | Pass criterion |
| --- | --- | --- |
| Parser boundaries | Run supported and unsupported fixtures | Every unsupported document is rejected explicitly; duplicate keys are never silently collapsed |
| Placeholder accuracy | Compare diagnostics with hand-labeled expected token sets | Exact agreement for every supported case, including escaped braces |
| Export fidelity | Edit one string and download the dictionary | Same key set and identical unedited string values after parsing |
| File identity | Import two files with the same filename | Distinct locale labels, working copies, and export filenames |
| Review usability | Six developers repair ten seeded structural defects each | At least five fix all ten without help, with no newly introduced structural errors |

Have each developer perform a matched manual review on a different fixture set and alternate task order. Continue if at least five finish faster with String Scout while maintaining accuracy. Invite them to try a compatible real dictionary, but collect only task outcomes and voluntary feedback, not their product strings.

If token diagnostics produce false positives, revise the syntax contract or reject that input before adding formats. If navigation is slow, simplify the issue list before expanding scope. Add other localization formats only with separate parsers, explicit contracts, and their own fixtures.

## Biggest risk
A narrow checker may be mistaken for complete localization validation. State the supported syntax before import and label the result "No issues found by these checks." The tool cannot establish translation quality, runtime compatibility with an arbitrary library, or correct plural behavior.
