# Craft Fair Desk

Estimate the sales mix needed to cover a booth, fit production batches into available time, compare wholesale quotes to your unit costs and reconcile the end-of-day stock count.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Market Table Target

See how many repetitions of your expected product mix would cover a table fee and other event costs. Identify the first item that runs out before the target.

[Read instructions](../skills/market-table-target/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/market-table-target)

### Example input

> The table costs &#36;90. One candle sells for &#36;10 and costs &#36;4, with nine in stock. One card sells for &#36;5 and costs &#36;2, with 30 in stock. Each basket is one of each.

### What to check

A basket contributes &#36;9, so ten baskets cover &#36;90. Only nine complete baskets are available. The basket plan is one candle and &#36;9 short of covering the fee.

An illustrative cost and inventory calculation only. Attendance, taxes and actual selling prices are not inferred.

## Maker Batch Clock

Turn a fair stock target into whole batches and schedule them into real work windows. Show partial evenings that cannot hold the next uninterrupted batch.

[Read instructions](../skills/maker-batch-clock/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/maker-batch-clock)

### Example input

> Three separate work windows of 50 minutes each. Target 19 greeting cards, no existing cards, six usable cards per batch and 45 minutes per uninterrupted batch.

### What to check

Four batches require 180 minutes. Only three fit, producing 18 cards. One piece is short and the last batch needs a new continuous 45-minute window.

Uses fixed saleable yield and uninterrupted batches. Setup, finishing time and any waiting periods must be supplied.

## Wholesale Unit Check

Separate materials, labor, packaging and order-level costs when reviewing a shop’s wholesale offer. See exactly when a larger order can cover a fixed setup cost.

[Read instructions](../skills/wholesale-unit-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/wholesale-unit-check)

### Example input

> A shop offers &#36;8 each for 20 pieces. Materials &#36;3 and packaging &#36;1 per piece. Ten minutes of labor per item at &#36;18 per hour. One setup cost of &#36;30.

### What to check

Unit cost before setup is &#36;7. Revenue is &#36;160 and included costs are &#36;170, a &#36;10 gap. The 20-piece price floor is &#36;8.50. At &#36;8 each, 30 pieces cover the same setup.

Uses seller-provided inputs. A cost floor excludes any unlisted costs or desired profit. No binding quotes.

## Stall Stock Close

Compare the units left after a market with sales, returns, gifts, damaged items and fresh deliveries. Keep overages and shortages visible even if they cancel in the total.

[Read instructions](../skills/stall-stock-close/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/stall-stock-close)

### Example input

> Red opened with 40. Sales 17, gifts 2, closing count 19. Blue opened with 20, sales 4, closing count 18. No other movements.

### What to check

Red expects 21 and is short 2. Blue expects 16 and is over 2. The net difference is zero, but two SKU counts differ and four absolute units need review.

Inventory only. A count variance does not establish loss, fault or payment settlement.
