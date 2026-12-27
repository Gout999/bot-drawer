# Guest List Desk

Plan group portraits, check table assignments, count meal choices and fill volunteer shifts. Keep attendance constraints visible and private notes out of public call sheets.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Wedding Photo Order

Turn a wedding group photo list into a timed call sheet. See who stays, who joins and who can leave after each shot. Check early departures, separate groups, missing names and an overfull time slot. Give your helper a short read-aloud list without private family notes.

[Read instructions](../skills/wedding-photo-order/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/wedding-photo-order)

### Example input

> 4:00–4:10. Two minutes each. Couple + Gran, couple + Gran + Jo, couple + Lee. Gran leaves by 4:05. Keep Jo and Lee apart.

### What to check

Three shots in six minutes. Finish Gran’s groups by 4:04. Four minutes slack. Separate Jo and Lee and do not broadcast the restriction.

Show one-minute nominal overrun plus incompatible G1. Do not silently drop or divide it. Keep private reasons out of caller list.

## Table Seat Fix

Fit families, teams or small parties into tables with different capacities. Keep must-sit and keep-apart rules visible in the planning copy. After a cancellation, get a revised seat plan with a short list of moves.

[Read instructions](../skills/table-seat-fix/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/table-seat-fix)

### Example input

> Tables Oak 4 and Pine 3. Groups A3, B2, C2 must stay intact. A must not share with B. Assign everyone.

### What to check

Oak B+C, Pine A. Seven of seven seated, no split and no empty seats.

No. Each table can seat one such group. Identify two unused but separated seats and propose a different capacity split.

## RSVP Meal Check

Reconcile RSVPs, unnamed guests, missing choices and vendor meals. Get an attendance range, a caterer summary and a short follow-up list. Keep dietary notes separate from meal counts.

[Read instructions](../skills/rsvp-meal-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/rsvp-meal-check)

### Example input

> Plated. A accepts for two, one fish, one blank. B declines but selected fish. C is pending for one. Photographer needs a vendor meal. All attendees eat.

### What to check

Two confirmed guests plus one vendor meal. One fish, one missing choice, one vendor meal. C pending and B excluded. Possible fourth diner if C accepts.

Twenty diners. Preference totals overlap. No invented 23 meals or exact food quantities.

## Shift Gap Finder

Compare volunteer availability with a shift list. Find gaps by time interval, respect role qualifications and travel buffers, and draft a privacy-friendly request for the slots that still need help.

[Read instructions](../skills/shift-gap-finder/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/shift-gap-finder)

### Example input

> Same room, no buffer. Welcome 09:00–10:00 needs 2, desk 10:00–11:00 needs 1. A available 9–11 both roles, B 9–10 welcome only. Max two hours each.

### What to check

A+B welcome, A desk. Three person-hours covered. Back-to-back is allowed with no buffer.

A cannot take the whole second shift. Flag all of it open, not just the travel gap.
