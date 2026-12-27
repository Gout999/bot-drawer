# Rental Turnover Desk

Test a cleaner’s route against arrival deadlines, count linen still in the wash, reconcile room checks and make a restock list for several properties. Use anonymous unit codes.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Turnover Route Check

Check one cleaner’s sequence of short-stay changeovers for access gaps, travel, preparation time and missed arrival deadlines. See the first bottleneck and which changes would actually help.

[Read instructions](../skills/turnover-route-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/turnover-route-check)

### Example input

> The team starts at 11:00. Unit A opens then, needs 90 minutes and is due by 13:00. Unit B opens at noon, is 20 minutes from A and needs 75 minutes before 14:00. No other buffers.

### What to check

A ends at 12:30 with 30 minutes spare. B starts at 12:50 and finishes at 14:05, five minutes late. Starting the day sooner cannot help if A releases at 11:00.

A proposed schedule cannot verify access, travel conditions or completion. Keep location and guest details private.

## Linen Return Clock

Find the first linen shortfall by item and time. Separate usable stock from loads still in transit, then calculate how much extra stock covers the tightest moment.

[Read instructions](../skills/linen-return-clock/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/linen-return-clock)

### Example input

> At the start there are 3 clean bath towels. Two rooms need 2 each at 14:00. A confirmed return of 2 clean towels is available at 14:30. No reserve.

### What to check

The 14:00 balance is −1. One extra clean towel is needed by 14:00. The projected balance after the 14:30 return is 1, which does not erase the earlier shortage.

Availability planning only. Confirm cleanliness and readiness separately. No silent substitution across items.

## Room Check Handoff

Compare a turnover checklist with the records that came back. Find missing evidence, reused references and conflicting reports without publishing guest details or property photos.

[Read instructions](../skills/room-check-handoff/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/room-check-handoff)

### Example input

> Required codes A-desk and A-floor each need a separate evidence ID. A-desk is reported pass with reference P1. An unexpected A-sink is reported pass. No A-floor entry.

### What to check

One of two required checks has reported evidence. Request A-floor and reconcile the extra A-sink entry. Do not release the property.

Reviews completeness of the supplied records only. The operator retains inspection and release decisions.

## Restock by Property

Calculate a restock list from usable counts, expected uses, confirmed deliveries and reserve targets. Round to whole packs and show where separate orders create leftovers.

[Read instructions](../skills/restock-by-property/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/restock-by-property)

### Example input

> A needs 5 soaps and has 2. B needs 4 identical soaps and has 2. There are no receipts or reserve. Six units per pack, separate property stock.

### What to check

The gaps are 3 and 2. Separate deliveries require 2 packs. A shared new pack can cover both gaps with 1 piece left over if someone can split and deliver it in time.

Only includes confirmed pieces available by the cutoff. Sharing new purchases requires an explicit distribution plan.
