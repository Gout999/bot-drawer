# Catalog Import Desk

Check a product file before a bulk change. Find duplicate variants, match image names to exact SKUs, compare two price lists and map a supplier sheet to a sample export.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Variant Collision Check

Check SKUs, option values and product groups before a bulk upload. See which color and size rows collide, which rows simply look similar and what needs checking in a fresh export.

[Read instructions](../skills/variant-collision-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/variant-collision-check)

### Example input

> All rows are variants of Tee. Columns are SKU, color, size. 007, Blue, S. 008, Blue, S. 009, Blue, M. 7, blue, M.

### What to check

Hold 007 and 008 for an exact option collision. Flag blue versus Blue for review. Preserve 007 and 7 as distinct IDs.

No writes, automatic merging, platform-specific guarantees or de-duplication of ambiguous variants.

## SKU Image Matcher

Compare a list of product codes to a folder listing. Separate clear matches from missing photos, ambiguous suffixes, duplicate slots and files with no matching product. Preserve zero-padded codes.

[Read instructions](../skills/sku-image-matcher/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/sku-image-matcher)

### Example input

> SKUs are 007, 7, XL and XL_1. Files are 007.jpg, 7_2.png, XL_1.jpg and cover.pdf. An optional _number denotes the photo slot.

### What to check

Two clear matches, one ambiguous XL_1, one excluded PDF. Do not merge 7 and 007 or choose an image for XL.

No external access or file edits. Names alone cannot verify the product in a photo.

## Price Change Queue

Compare two price snapshots without risking a bulk overwrite. Review new, missing, conflicting and unusually large changes, with clear treatment of unknown prices, zero and leading zeros.

[Read instructions](../skills/price-change-queue/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/price-change-queue)

### Example input

> Compare selling prices in USD per unit. Old 007=10, 7=15, A=0, C=9. New 007=12, 7=15, A=5, D=9. Flag absolute changes of at least 20%.

### What to check

007 rises &#36;2 or 20% and is flagged. 7 stays &#36;15. A rises &#36;5 from zero, percent unavailable. C old only, D new only.

Price comparison only. No selling-price decisions, files uploaded to a store, or automatic tax handling.

## Import Column Map

Line up a supplier’s columns with your target template. Find exact matches, uncertain aliases, unused fields, duplicated headers and unfilled required columns before testing a small sample.

[Read instructions](../skills/import-column-map/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/import-column-map)

### Example input

> Source headers are item_code, name, cost, shade. Target requires SKU, name, retail, color. Confirmed aliases are item_code to SKU and shade to color. Map them.

### What to check

Three confirmed mappings. Hold retail for a decision, leave cost unused. Do not invent markup.

Never guess a destination schema or populate unresolved price, identity and inventory fields.
