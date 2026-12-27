# Subtitle Review Desk

Check reading speed and overlapping captions, calculate a two-point timing correction, compare source and translated cues, and flag terminology differences using a supplied glossary.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Caption Speed Review

Check supplied captions for overlaps, out-of-order timing, short gaps and reading speed. Use your own delivery limits and see the exact cues that require an editor.

[Read instructions](../skills/caption-speed-review/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/caption-speed-review)

### Example input

> Our brief allows 17 characters per second including spaces. Cue 1 runs from 00:00:02,000 to 00:00:04,000 and has 40 visible characters. Cue 2 starts at 00:00:03,900.

### What to check

Cue 1 is 20 characters per second. Reduce by six characters for a two-second slot or allow at least 2.353 seconds. The next cue overlaps by 100 ms.

Timing review only. Delivery specifications are user-defined, and an excerpt cannot establish full-program compliance.

## Subtitle Drift Check

Diagnose a constant offset or gradual drift from two matched points. Test a third point before shifting the entire SRT and flag timing that would fall below zero.

[Read instructions](../skills/subtitle-drift-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/subtitle-drift-check)

### Example input

> Subtitle time 10 seconds should be 11 in the video. Subtitle 110 should be 113. Predict the target for subtitle 60, then compare with observed video 62.4.

### What to check

Scale is 1.02, offset +0.8 seconds. Subtitle 60 maps to 62.0. The independent prediction is 0.4 seconds early.

No frame-rate inference or claims of synchronization without independent evidence. No changes to media files.

## Bilingual Cue Check

Reconcile two subtitle drafts by cue ID, compare time boundaries and list missing, empty, extra or duplicated rows. Keep legitimate splits and merges open for review.

[Read instructions](../skills/bilingual-cue-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/bilingual-cue-check)

### Example input

> Reference cues 1, 2, 3. Revision cues 1, 3, 4. Cue 1 has the same times. Cue 3 starts 50 ms later and ends 110 ms later. Tolerance 50 ms inclusive.

### What to check

Pair 1 and 3. Reference-only 2 and revision-only 4 need review. Cue 3 starts at the tolerance boundary and only its end exceeds it by 60 ms.

Structural comparisons do not verify the translated meaning or recover absent dialogue. Split and merged cues need human review.

## Glossary Spot Check

Check short bilingual segments against a supplied glossary. Trace missing names, conflicting instructions and possible wording changes to the rows that need a translator.

[Read instructions](../skills/glossary-spot-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/glossary-spot-check)

### Example input

> Glossary English to Spanish: Save draft → Guardar borrador. Pair A reads Save draft / Guardar borrador. Pair B reads Save draft / Guardar copia. Pair C reads Open / Abrir.

### What to check

A contains the preferred form. B needs review because Guardar borrador is absent. C does not trigger this rule. Two rows are checked against the term and one is flagged.

A term match is a narrow consistency check. Morphology, context and conflicting rules require a translator.
