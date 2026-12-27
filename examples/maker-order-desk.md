# Maker Order Desk

Check personalization before making an item, group garments for printing and packing, compare listings across stores, or compare vendor bids at the quantity you actually need.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Custom Order Proof

Check a custom order before printing, engraving or stitching. Compare buyer messages with your options, catch spelling or quantity conflicts, and get one clear question for the buyer plus a production card. Works with pasted text. No store access or order changes.

[Read instructions](../skills/custom-order-proof/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/custom-order-proof)

### Example input

> Two navy mugs. One name and one ink each. Order says Ana and Léa. Message says ‘Lea in gold please’. Options are gold or white. Draft my question.

### What to check

Hold for Ana's ink and the exact Léa/Lea spelling, retain gold for the second mug subject to identity. Ask once. Two items on the card.

Show 6 characters, preserve O’Neil, request a shorter approved spelling. No invented default, shipment or cancellation.

## Team Print Roster

Turn a redacted apparel order into a print queue, size totals and a packing list. Keep jersey numbers like 07 intact, flag unconfirmed sizes and trace each unit back to a bag ID.

[Read instructions](../skills/team-print-roster/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/team-print-roster)

### Example input

> Adult navy tee, front logo each. Bag A, M, 2 blank backs. Bag B, S, 1 with back 07. Bag C, size missing, 1 blank back. Make press and bag lists.

### What to check

Four physical units, three ready and one on hold. Bag B keeps 07. Three ready front prints and one back print. Each bag maps to its units.

Keep both rows visible, clarify duplicates and quantities. Do not silently combine or count them as confirmed.

## Crosslist Stock Check

Paste two inventory exports or short listing lists. Find sold one-offs still active elsewhere, duplicates and items missing from a channel. See the source row behind each flag. Designed for resellers comparing marketplaces by hand. It never connects to a store or delists anything.

[Read instructions](../skills/crosslist-stock-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/crosslist-stock-check)

### Example input

> One physical unit each. A SKU 007 red sold, 008 blue live. B SKU 007 red active, 8 blue active. SKUs use leading zeros.

### What to check

Flag 007 once for manual review. Keep 008 and 8 distinct. Reconcile all four rows and never delist.

No evidence of zero stock. No second deduction, deletion or claim of access.

## Pack Quote Compare

Normalize supplier quotes with different pack sizes, minimum orders, freight and setup costs. See how much you would actually need to buy, how many pieces would be left over and which missing fee could change the result.

[Read instructions](../skills/pack-quote-compare/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/pack-quote-compare)

### Example input

> Need 110 matching mailers. A sells packs of 25 for USD 20, minimum 100 pieces, plus USD 9 freight. B sells packs of 40 for USD 35 delivered. No other fees.

### What to check

A buys 125 for &#36;109 with 15 extra. B buys 120 for &#36;105 with 10 extra. B is &#36;4 lower despite the higher price per purchased piece.

&#36;17 freight ties B. No unconditional winner.
