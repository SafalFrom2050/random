# App Idea of the Day: Steep Compare
Date: 2027-01-02 (Japan)

## Concept
A personal tea-brewing notebook that compares two trials side by side, showing which recorded settings changed and which cup the drinker preferred.

## Target users
Home tea enthusiasts who experiment with the same tea but struggle to remember whether a different amount, water temperature, or steeping time produced a cup they liked better.

## Problem
A favorite brew is hard to repeat when its details are scattered across notes. Star ratings alone do not explain what changed, while a detailed tasting spreadsheet can turn a relaxing habit into data entry.

## Core workflow
1. Create a tea entry with a name and optional batch or purchase note.
2. Record a brew's leaf mass, water volume, temperature, steeping time, and infusion number.
3. Duplicate that trial and adjust the settings for the next cup.
4. Compare the trials, add short taste notes, and choose a preference or mark the result inconclusive.
5. Save a preferred recipe as a starting point for another session.

## MVP features
- Named teas and optional batch labels.
- Brew trials with metric measurements and explicit unknown values.
- Duplicate-and-adjust entry with a visible change summary.
- Pairwise comparisons with free-text aroma, taste, and texture notes.
- Local recipe storage, CSV export, and a JSON backup.

## Comparison rules
Keep each saved trial under a stable ID. Duplicating creates a separate draft; it does not overwrite the earlier cup. Highlight every changed recorded field, including vessel and water notes, rather than assuming the user changed only one variable.

Allow a comparison to record A preferred, B preferred, no preference, or inconclusive. Do not infer preference from a numerical rating or treat a missing answer as a tie. Keep the comparison result separate from each trial so one cup can appear in more than one comparison.

A saved recipe is a snapshot of a trial's settings, with its source trial linked. Editing a later brew must not silently change that recipe. Let the user revise the recipe deliberately while retaining the original trial.

## Build approach
Build a mobile web app with a quick brew form, tea history, and a side-by-side comparison screen. Use a local database for teas, trials, recipes, and comparisons, and save drafts after changes. Start with grams, milliliters, degrees Celsius, and seconds; validate numeric fields and keep blank measurements unknown instead of inserting defaults.

Store entered measurements as decimal values with explicit units and avoid rounding the saved input. A difference between an unknown and a measured value should read "not comparable," not zero. Keep vessel and water descriptions as optional text. Cache the app after its first load; accounts, synchronization, automatic tea recognition, timers, recommendations, and health claims are outside the MVP.

## Export and recovery
Export trials and comparisons as separate CSV files with stable IDs for cross-reference. A versioned JSON backup also includes recipes, drafts, and links between records. Validate references and measurement formats before restoring into a separate collection; do not merge teas merely because names match.

Explain that local browser storage can be cleared and offer a backup after several sessions. The app stores notes and measurements, with no need for camera, microphone, or location access.

## Validation plan
Recruit six home tea enthusiasts. In an observed task, each records two prepared trials, duplicates one, changes two settings, and creates a comparison with an inconclusive result.

Proceed if at least five enter a trial within one minute from prepared information, identify both changed settings without help, and later retrieve the exact settings of a saved recipe. Require every difference and missing-value label to match a separately prepared reference.

Test decimal measurements, unknown values, recipe snapshots, draft recovery, and restoring a backup in another browser. No comparison may point to a missing trial, and editing a copied draft must not modify its source.

Run a two-week pilot and continue if at least four participants use it in three sessions and choose it over their existing notes. Collect task outcomes and voluntary feedback while allowing tasting notes to remain private. If entry feels burdensome, shorten the form before adding charts.

## Biggest risk
Detailed records can imply a controlled experiment even though ingredients, water, vessels, and personal taste vary. Show recorded differences without claiming that one setting caused the preference. Keep inconclusive results easy to record and focus on helping the user repeat a cup they enjoyed.
