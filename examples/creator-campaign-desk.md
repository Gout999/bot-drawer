# Creator Campaign Desk

Turn a campaign tracker into a list of overdue posts, missing files and tracking labels to review. Recalculate pooled campaign rates from supplied totals.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Creator Post Ledger

Match a campaign plan to its evidence log by deliverable ID. Split late submissions, posted items awaiting proof, unverified claims and work still due.

[Read instructions](../skills/creator-post-ledger/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/creator-post-ledger)

### Example input

> Cutoff 2027-05-10. P1 due May 8, P2 due May 9 and P3 due May 12. The log gives P1 posted May 9 with proof E1, and P2 posted May 8 without a reference. No entry for P3.

### What to check

One documented posting, P1, is one day late. P2 is reported on time but needs proof. P3 is upcoming. No item can be declared a confirmed non-post.

Evidence references are labels only. No links, posts, accounts or agreements are independently verified.

## UTM Label Audit

Review campaign link labels for blank or repeated UTM parameters, naming differences and duplicate combinations that may hide which placement drove a click. No URLs are opened.

[Read instructions](../skills/utm-label-audit/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/utm-label-audit)

### Example input

> Placements P1 and P2 both use source newsletter, medium email, campaign spring and content hero. P3 repeats utm_source and puts utm_content after the fragment marker. Require a unique content value per placement.

### What to check

Flag P1 and P2 as a shared attribution combination. P3 has a repeated source and no usable content in the query. Review the labels before comparing placements.

Checks supplied query text under a chosen convention. It cannot verify a destination, analytics configuration or actual conversions.

## Creator Asset Check

Check a list of video deliverables against received file versions. Separate raw footage, final edits and captions. Hold newer unapproved versions instead of treating them as replacements.

[Read instructions](../skills/creator-asset-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/creator-asset-check)

### Example input

> Clip C7 needs raw revision 1, edit revision 3 and captions revision 2. Received raw 1 as F1, edit 2 as F2 and edit 4 as F3.

### What to check

Only the raw file matches. Request approved edit 3 or a decision on revision 4. Edit 2 is older. Captions 2 are missing. One of three required slots is covered.

Checks asset labels and version numbers. File contents, rights, approvals and live posts need separate confirmation.

## Pooled Ad Rates

Calculate combined CPM, click-through rate and cost per click using summed counts. Compare the pooled result with a simple average and flag missing metrics or undefined rates.

[Read instructions](../skills/pooled-ad-rates/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/pooled-ad-rates)

### Example input

> Two non-overlapping placements use USD and the same click definition. A spent &#36;10 for 1,000 impressions and 20 clicks. B spent &#36;90 for 9,000 impressions and 45 clicks.

### What to check

The campaign has &#36;100 spend, 10,000 impressions and 65 clicks. CPM is &#36;10.00, CTR is 0.65% and CPC rounds to &#36;1.54. The simple 1.25% mean of row CTRs overstates the pooled value by 0.60 percentage points.

Requires comparable, non-overlapping rows. No ad account, attribution or revenue data are verified.
