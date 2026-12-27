# Support Queue Desk

Reconcile ticket counts, count staffed minutes to first reply, check template placeholders and compare issue rates across periods. Work from anonymized exports.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Ticket Flow Check

Replay opened, resolved and reopened ticket IDs in order. Compare the expected open set with the final export, even if opposing errors cancel in the headline count.

[Read instructions](../skills/ticket-flow-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/ticket-flow-check)

### Example input

> Opening queue A and B. In order, event 1 resolves A, 2 creates C and 3 reopens A. The final export lists A, C and D.

### What to check

The expected set is A, B and C. Both totals are three, but B is absent from the export and D is unexpected. Check queue filters and missing transitions.

Only reconciles the supplied snapshots. Merged, transferred or historically resolved tickets may need more history.

## Staffed Reply Clock

Count staffed minutes between opening and the first human reply. Use explicit shifts for lunch breaks, overnight coverage and holidays. Separate waiting requests from completed replies.

[Read instructions](../skills/staffed-reply-clock/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/staffed-reply-clock)

### Example input

> Staffed shifts on 2027-06-02 are 09:00–12:00 and 13:00–17:00. A opens at 11:50 and receives a human reply at 13:15. B opens at 11:40 and is still waiting at 13:20. The target is 30 staffed minutes.

### What to check

A waited 85 wall minutes and 25 staffed minutes, within target. B has waited 40 staffed minutes, ten over target. Only A belongs in the completed-reply denominator.

Requires complete coverage, clear reply definitions and a common time system. This is an operational calculation only.

## Reply Template Check

Compare double-brace placeholders in reply drafts with an allowed field list. Flag misspellings, empty fields, broken braces and required values absent from a template.

[Read instructions](../skills/reply-template-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/reply-template-check)

### Example input

> Allowed fields are first_name and order_id. Require first_name. T1 reads Hello {{first_name}}, update on {{order_id}}. T2 reads Hello {{First_Name}}, update on {{order_id}.

### What to check

T1 has both known fields. T2 has a case mismatch on First_Name, lacks the exact required first_name and has an unclosed order_id placeholder. Preview both with synthetic data.

Checks plain double-brace identifiers only. Conditional expressions and platform-specific rendering need a preview in the original system.

## Issue Share Shift

Compare two periods of support tickets by issue. See how an issue can grow in number while becoming a smaller fraction of all requests. Includes a remainder check.

[Read instructions](../skills/issue-share-shift/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/issue-share-shift)

### Example input

> Last period had 100 cases, including 30 delivery and 60 billing. This period has 200 cases, including 40 delivery and 150 billing. Each ticket has a single reason.

### What to check

Delivery grew by 10 but fell from 30% to 20%, a drop of ten percentage points. Billing gained 90 and rose from 60% to 75%. Ten tickets are outside the supplied categories in each period.

Disjoint issue counts are required. A change of mix cannot by itself identify a cause.
