# Club Tournament Desk

Make a round robin, check a court schedule for clashes, calculate a table from completed scores and size an elimination draw. Use team codes only.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Club Round Robin

Generate a fixed-team round robin and split each round across available courts. Show byes for odd numbers, court slots and the last finish.

[Read instructions](../skills/club-round-robin/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/club-round-robin)

### Example input

> Five entrants A through E play each other once. Two courts are available. Games last 12 minutes with three minutes to change over between slots.

### What to check

There are 10 games in five rounds and five physical slots. Each team plays four games and receives one bye. Duration is 5 × 12 + 4 × 3 = 72 minutes.

Uses fixed teams, equal-length slots and one fixture per pair. A separate review is needed for availability, rest and court restrictions.

## Court Clash Review

Check a proposed schedule for a court used twice, a team playing two games at once, short turnaround and repeated matchups. Supports different match lengths.

[Read instructions](../skills/court-clash-review/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/court-clash-review)

### Example input

> M1 on court 1 pairs A and B from minute 0 to 20. M2 on court 2 pairs A and C from 18 to 35. M3 on court 1 pairs D and E from 20 to 40. Require five minutes for teams and two for courts.

### What to check

A is double-booked for two minutes in M1 and M2. Court 1 has zero minutes between M1 and M3, two short of its required turnaround. Three matches are involved in two issues.

Checks stated intervals and minimum gaps. Confirm participant availability and all venue constraints before distributing a schedule.

## League Table Audit

Build a league table from final scores using your win, draw and loss points. Keep unfinished games out of the table and show unresolved ties without inventing rules.

[Read instructions](../skills/league-table-audit/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/league-table-audit)

### Example input

> Teams A, B and C play once each. A beats B 2–0, B beats C 2–1 and C beats A 1–0. A win earns three, a draw one and a loss zero. No tie-break is specified.

### What to check

All teams have three points and share first place by points. Score differences are A +1, B −1 and C 0. They sum to zero. The differences cannot break the tie without an agreed rule.

Designed for one round robin and one completed score per pair. Special scoring, tie-break or withdrawal rules need organizer input.

## Draw Size Planner

Size a single-elimination draw, show the first-round byes and count court slots for every round. See how much time the tournament needs without predicting winners.

[Read instructions](../skills/draw-size-planner/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/draw-size-planner)

### Example input

> Ten teams enter a single knockout with two courts, 15-minute games and three-minute changeovers. Rounds cannot overlap and there is no third-place match.

### What to check

Draw size 16 with six byes. Played games by round are 2, 4, 2 and 1. The nine matches need five court slots and four changeovers, totaling 87 minutes.

Counts an unseeded structure. It does not choose bye recipients, set recovery policies or forecast results.
