# Team Operations Desk

Keep meeting commitments separate from suggestions, trace project dependencies, document a repeatable process and turn source updates into a weekly status report with evidence.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Meeting Action Register

Turn messy meeting notes into decisions, confirmed commitments and suggestions that still need an owner. Tie every item to a specific line and mark dates that depend on context.

[Read instructions](../skills/meeting-action-register/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/meeting-action-register)

### Example input

> Meeting notes. L1 Pat suggests a brochure. L2 Jo asks Kai to send a quote. L3 Kai says I’ll send the quote tomorrow. L4 The team agrees on blue. No meeting date supplied.

### What to check

One quote commitment owned by Kai with unresolved relative date, one decision on blue and one brochure suggestion. Link L2 and L3.

Draft register only. A proposed task stays unconfirmed until there is evidence of acceptance.

## Blocked Task Map

Trace a blocked task to unfinished work, a missing reference or a dependency loop. See what can start now and which single check would unblock the most downstream work.

[Read instructions](../skills/blocked-task-map/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/blocked-task-map)

### Example input

> All tasks are open except A done. B needs D. D needs B. C needs A and B. E has no prerequisites. F needs missing code X.

### What to check

B and D are loop members. C is downstream of the loop. E can start and F needs an external reference. A stays complete.

No tracker changes or unsupported completion promises. Dependencies require explicit evidence.

## Walkthrough to SOP

Convert an ordinary business walkthrough into a short operating procedure. Separate the usual path from exceptions, mark steps missing proof and give a new teammate a dry run to try.

[Read instructions](../skills/walkthrough-to-sop/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/walkthrough-to-sop)

### Example input

> The operator checks each parcel label. If the order code is missing, set the bag aside for the lead. Otherwise scan it, compare the displayed count to the packing list and move matching bags to the ready shelf.

### What to check

Capture the missing-code stop and matching path. The count-mismatch action is unspecified and must remain open.

Requires supplied walkthrough content. No live actions or claims of compliance or formal approval.

## Weekly Change Brief

Compare two weeks of project notes and draft a short update for leadership. Catch reopened work, dates that moved, blockers and items that simply fell out of the report.

[Read instructions](../skills/weekly-change-brief/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/weekly-change-brief)

### Example input

> Old weekly report. A open, forecast 2027-01-08. B done. C open. New report. A blocked, forecast 2027-01-11. B reopened. D added. Draft a weekly update.

### What to check

A moved three calendar days later and is blocked. B reopened, D is new and C is missing without a confirmed outcome.

No invented status, commitment or approval. Distinguish forecasts from baselines and dates from durations.
