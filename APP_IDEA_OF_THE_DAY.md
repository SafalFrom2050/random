# App Idea of the Day: Lesson Loop
Date: 2026-12-05 (Japan)

## Concept
A small practice notebook that turns a music lesson's feedback into a few specific exercises for the week.

## Target users
Adult beginners taking weekly instrument lessons and practicing independently between sessions.

## Problem
A note like “work on timing” does not say which passage to repeat, how slowly to start, or what improvement to listen for. Students return having practiced a lot without addressing the teacher's actual request.

## Core workflow
1. After a lesson, enter up to three practice tasks in the teacher's wording.
2. Add a passage reference, starting tempo if relevant, and a clear listening goal.
3. Open a task during practice and mark attempted sessions with a brief observation.
4. Before the next lesson, review unresolved questions with the teacher.

## MVP features
- Weekly task cards with piece and passage references.
- Optional tempo and repeat-count fields.
- One-tap practice attempt log with a short note.
- Next-lesson question list and printable summary.

## Build approach
Build an offline Flutter app with SQLite. Keep task definitions separate from dated practice attempts so editing a goal does not erase prior observations. Start with text and manual entry; sheet-music storage, recording analysis, and teacher accounts are outside the MVP.

## Validation plan
Recruit eight adult learners and their willing teachers for three lesson cycles. Compare whether learners can explain each week's assignments and whether teachers find the next-lesson summary useful.

## Biggest risk
Logging could replace focused practice with busywork. Limit the default weekly plan to three tasks and require no duration tracking, streaks, or lengthy daily reports.

## Review rules and pilot decision
Label each practice log as an attempt rather than proof of mastery. Keep “needs clarification” separate from “not attempted,” and carry questions forward without silently copying every unfinished task into the next week. For example, a task might read “bars 9–12, start at 60 BPM; listen for even eighth notes.” The student confirms its interpretation with the teacher rather than relying on an app-generated exercise.

At each pilot lesson, ask the student to describe their tasks before showing the teacher's notes. Continue if at least six of eight learners accurately explain all active tasks in the final two cycles and their teachers rate the summary useful for choosing the next practice plan. Track task-entry time and skipped logs separately; simplify if median weekly entry exceeds three minutes. Treat the small pilot as a test of clarity and adoption, without claiming it proves improved musical ability.
