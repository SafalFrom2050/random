# App Idea of the Day: Retry Notebook
Date: 2026-12-30 (Japan)

## Concept
A personal study notebook that turns a missed question into a later retry, keeping the learner's correction hidden until they have written a fresh attempt.

## Target users
Adult exam learners who already keep an error notebook and want a quicker way to revisit their own questions and corrections.

## Problem
Rereading a correction can feel familiar without showing whether the learner can solve the question again. Paper error notebooks also make it hard to distinguish questions that were retried successfully from ones that were merely reviewed.

## Core workflow
1. Add a question, its source reference, and the learner's correction.
2. Tag the original difficulty, such as misunderstanding, missed condition, or arithmetic slip.
3. Choose a future retry date.
4. Open the question without the correction and write a new attempt.
5. Reveal the correction, record a self-assessment, and choose whether to retry again.

## MVP features
- Text-based question and correction cards with topic tags.
- A due list and a question-only attempt screen.
- Separate written attempts and self-assessments.
- Manual next-review dates and a visible attempt history.
- Local storage and downloadable backups.

## Review workflow and boundaries
Treat each retry as a draft until the learner explicitly finishes or reveals the correction. Revealing without an attempt is allowed, but record the result as "Reviewed without attempt" rather than successful practice. Once revealed, keep the saved attempt text unchanged; later reflections go into a separate note.

Offer four self-assessments: solved independently, partly solved, not solved, and unsure. Never infer one from time spent or text length. Let users leave the next date unset, with those cards listed separately from due cards. Use the learner's local calendar date for due status, and show overdue items without automatically assigning failure.

Do not show correction snippets in the due list, search results, or attempt-screen navigation. Topic and question title remain visible. A clear Reveal action makes the change deliberate.

## Build approach
Build a mobile-friendly web app with capture, due-list, attempt, and history views. Cache it after the first load and store cards and attempts in a local database. Keep question content and correction content separate in the view model. Start with plain text; images, automatic grading, generated questions, accounts, cloud sync, and predictive learning schedules are outside the MVP.

## Storage and interruption recovery
Use stable IDs for notebooks, cards, content revisions, and attempts. An attempt references the revision containing its question and correction for that session, so later card edits do not rewrite what the learner originally reviewed.

Save the attempt draft as the learner types, with a visible saved indicator. Commit revealing the correction and the current attempt snapshot together; a failed save must leave the app in a recoverable state without falsely marking a retry complete. Reopening an unfinished session returns to the question-only view.

Editing a card during an active retry requires saving or discarding that retry first. Keep completed attempts until the learner deliberately deletes the card and its history, with a confirmation showing what will be removed.

## Backup, export, and scope
Export a versioned JSON backup containing cards, revisions, drafts, attempts, ratings, and next-review dates. Validate IDs, revision references, and date formats before restoring into a separate notebook. Do not merge cards merely because their titles match.

Offer a readable Markdown export with a preview of whether corrections and attempt history are included. Escape content appropriately so ordinary study text cannot become active markup in the app's preview. Backups include all corrections, regardless of what is currently hidden in the review screen.

Explain that local browser storage can be cleared and that downloaded backups need to be kept by the learner. Keep the pilot on one device per learner. Defer notifications until manual review sessions prove useful; the initial due list requires opening the app.

## Validation plan
Recruit eight adult learners with existing error notebooks. In an observed setup, each adds five of their own missed questions, then completes one retry with an attempt and one review without an attempt.

| Check | Method | Pass criterion |
| --- | --- | --- |
| Capture effort | Time question and correction entry from prepared text | At least six learners create a card within 90 seconds without help |
| Correction visibility | Inspect due list, search, navigation, and a resumed draft | No correction appears before an explicit Reveal action |
| Outcome clarity | Compare attempted and skipped retries in history | All eight learners distinguish a review without attempt from a self-rated solution |
| Revision history | Edit a correction after a completed retry | The old attempt still points to the revision used at the time |
| Recovery | Interrupt typing, reopen offline, and simulate a failed completion save | Saved text survives and no retry is falsely completed |
| Backup fidelity | Restore a prepared notebook on another browser | Cards, revisions, drafts, attempts, ratings, and calendar dates match |

Run a two-week pilot. Continue if at least six learners complete three retry sessions and choose Retry Notebook over their existing notebook. Count sessions and voluntary feedback; participants can keep their study content private.

If capture is slow, reduce required fields before adding rich media. If users mainly reveal without attempting, interview them about friction and question suitability rather than treating that behavior as failure. Recheck correction visibility and recovery before expanding beyond the pilot.

## Biggest risk
Self-assessment can overstate understanding, and reminders alone do not demonstrate learning. Preserve the learner's actual attempt alongside their rating and encourage comparison with their own correction. Evaluate the product's usefulness and review behavior without claiming that it improves exam scores.
