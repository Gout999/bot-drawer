# Classroom Activity Desk

Help instructors check coverage of their original practice sets, catch duplicated choices, map a teacher-supplied key to a reordered version and schedule activity stations with transition time.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Practice Set Coverage

Compare the points in an original practice set with an instructor’s target by learning objective. Find gaps, double counting and unassigned work before distributing the set.

[Read instructions](../skills/practice-set-coverage/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/practice-set-coverage)

### Example input

> Targets are 5 points for models and 5 for examples. Q1 models 4, Q2 models 2, Q3 examples 4.

### What to check

The 10-point total agrees. Models has 6, one above target. Examples has 4, one below target. Recheck the allocation for one point rather than declaring full alignment.

For author review only. It checks allocation labels, not learner achievement, question validity or eligibility.

## Quiz Option Review

Find duplicated options, incomplete keys and repeated item IDs in a teacher’s own practice questions. Show which rows need an instructor to review the wording.

[Read instructions](../skills/quiz-option-review/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/quiz-option-review)

### Example input

> My single-answer practice item Q7 has key C and choices A lake, B river, C river. Q8 has key D and only three distinct choices.

### What to check

Flag Q7 because B and C have the same text, including the keyed option. Flag Q8 because D has no matching option. The author must resolve both.

Structural review only. No factual validation of a key, grading, or recovery of withheld answers.

## Version Key Map

Verify reordered question versions and permuted answer choices against your own master key. Reject omissions and duplicated codes before creating a version-specific check sheet.

[Read instructions](../skills/version-key-map/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/version-key-map)

### Example input

> Original Q1 has key B of ABC. Q2 has key C of ABC. Version 2 shows Q2 options CAB followed by Q1 options BAC. Each letter means the original label shown in that new position.

### What to check

Version 2 has A for Q2 and A for Q1. Checking the first position yields original C and B respectively. Keep the original IDs in the audit trail.

Requires an authorized complete master and an explicit permutation. No answer inference or student grading.

## Station Round Plan

Give each small group a turn at every station with no double bookings. Reserve time for setup, transitions and closing, then return a printable rotation table.

[Read instructions](../skills/station-round-plan/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/station-round-plan)

### Example input

> Four groups, four stations, 45 minutes. Allow 5 minutes at the start, zero closing minutes and 2 minutes between rotations. Each activity needs at least 8 minutes.

### What to check

Four rounds require 3 transitions totaling 6 minutes. The remaining 34 minutes give 8 per round with 2 spare. All 16 group-station pairs occur once.

Simple cycles assume each station accepts one group at a time. Accessibility, material and staff constraints need facilitator review.
