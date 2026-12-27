# Print Batch Desk

Check filament by weight, estimate a batch from slicer totals, assign plates across printers and count how many complete kits pass inspection.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Spool Remainder

Weigh a spool, subtract the matching empty spool and a chosen reserve, then compare the balance with the slicer estimate. Keep colors and materials separate.

[Read instructions](../skills/spool-remainder/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/spool-remainder)

### Example input

> Spool A weighs 415 g with an empty spool weight of 205 g. Keep 15 g in reserve. Two planned plates need 125 g and 78 g from A, including supports.

### What to check

A has 210 g net and 195 g available. The two plates require 203 g together, leaving an 8 g shortage against the chosen reserve.

The result depends on an accurate empty weight, reserve and slicer total. It cannot sense material or control a printer.

## Slicer Cost Sheet

Turn slicer grams and print time into a transparent cost subtotal. Apply per-plate fees, active finishing time and a one-time setup separately, then show the cost per delivered part.

[Read instructions](../skills/slicer-cost-sheet/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/slicer-cost-sheet)

### Example input

> Make eight desk clips in two identical runs. Each run uses 160 g at &#36;25 per kg, takes 120 machine minutes at &#36;3 per hour and costs &#36;1 in other run fees. The order needs 30 minutes of finishing at &#36;18 per hour and one &#36;5 setup.

### What to check

Material &#36;8, machine time &#36;12, other run fees &#36;2, finishing &#36;9 and setup &#36;5 total &#36;36. The included cost is &#36;4.50 per delivered clip.

Uses only the supplied costs. It neither inspects a model nor sends an estimate.

## Plate Queue Plan

Assign whole jobs to eligible printers in a fixed priority order. Include current busy time and reset gaps, then show waiting time and the last finish against a deadline.

[Read instructions](../skills/plate-queue-plan/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/plate-queue-plan)

### Example input

> Printer A is ready at minute 0 and B at 20. Reset takes 5 minutes between jobs. Run plates in this order. X takes 40 minutes on either, Y takes 30 on A only, Z takes 20 on either. Deadline is minute 70.

### What to check

A runs X from 0 to 40 and Y from 45 to 75. B runs Z from 20 to 40. The last finish is 75, five minutes past the target. This order may be improvable.

A fixed-priority schedule uses the stated durations and confirmed machines. No controls or live print data are accessed.

## Kit Part Yield

Reconcile accepted pieces, rejects and prior stock against one parts list. Find the component limiting finished kits and count missing pieces by type.

[Read instructions](../skills/kit-part-yield/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/kit-part-yield)

### Example input

> Target 12 desk sets. Each needs one base and two clips. There are no prior parts. The batch made 13 bases with one reject and 25 clips with two rejects.

### What to check

There are 12 usable bases and 23 clips. Eleven sets can be assembled, leaving one base and one clip. One more accepted clip reaches the 12-set target.

Counts only. Confirm all required parts, compatible revisions and inspection results independently.
