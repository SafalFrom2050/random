# App Idea of the Day: Sample Town
Date: 2026-12-16 (Japan)

## Concept
A local visual tool for creating small, internally consistent fictional datasets for product demos and UI prototypes.

## Target users
Designers and frontend developers who need believable sample projects, tasks, or inventory records without copying production data.

## Problem
Handwritten demo rows often disagree: a task refers to a project that does not exist, a status count differs from the detail view, or every record has the same unrealistic short title.

## Core workflow
1. Define a few tables and their fields.
2. Add simple constraints and links between tables.
3. Generate and inspect a small dataset, then edit selected examples.
4. Validate the result and export it for the prototype.

## MVP features
- Visual field editor with text, number, choice, date, and identifier types.
- Links to existing records in another table.
- Row preview, editable examples, and validation messages.
- JSON and CSV exports with a reusable project definition.

## Build approach
Build a desktop browser app that generates and validates records on the device. Use a seeded random generator and explicit user-defined value lists. Start with up to five tables and 1,000 total rows. Leave production imports, remote database connections, and AI text generation outside the MVP.

## Validation plan
Recruit eight designers or frontend developers to prepare a project-and-task demo dataset. Compare preparation effort and consistency defects with their normal handwritten fixtures.

## Biggest risk
Plausible-looking examples may omit the edge cases that expose UI problems. Make scenario choices visible and let users deliberately include empty optional fields, long labels, and unusual but valid values.

## Field rules
Each field has a stable internal ID, a display name, a type, and a required flag. For numbers, support an inclusive minimum and maximum; for choices, require an explicit list. Dates use a user-chosen calendar range and export as date-only strings. Text comes from editable fictional word lists or supplied examples, with optional length limits. Reject impossible settings before generation, such as a minimum above the maximum. Show the requested and actual counts for optional blanks and long-label scenarios rather than hiding their distribution behind a generic realism setting.

## Linked records
Generate parent identifiers before dependent records and choose references only from that generated parent set. Keep the first version to acyclic table relationships; explain any cycle and ask the user to simplify it. A required reference cannot target an empty table. Deleting a referenced row produces a visible validation error until the user repairs or removes dependent references. Manual edits remain subject to the same type, required, uniqueness, and reference checks as generated values. Do not imply that a valid dataset covers every rule of the user's application.

## Reproducibility and export
Save the schema, seed, value lists, generator version, and manual overrides in the project file. The same project and generator version must recreate the same records; changing the seed creates a new preview without discarding saved edits until the user chooses how to proceed. Export one JSON bundle or one CSV per table, plus a manifest describing field types, row counts, and relationships. Mark exports clearly as fictional sample data. CSV exports must use documented escaping and offer spreadsheet-safe handling of formula-like text, while the JSON export preserves exact values.

## Pilot decision
Use a fixture task requiring three projects, twelve tasks, unique IDs, valid project references, and at least two intentional edge cases. Continue if at least six of eight participants produce the requested dataset within ten minutes without assistance and can explain which scenarios are represented. Validate every exported reference and field constraint, and verify identical records after reopening the same saved project. Any broken reference, lost manual edit, or mismatch between preview and export blocks expansion until fixed. Measure preparation time against each participant's normal method and ask whether they would reuse the tool before adding more generator types.
