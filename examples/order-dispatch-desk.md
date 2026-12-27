# Order Dispatch Desk

Group open order lines into a pick list, compare a purchase order to split deliveries, test a uniform carton layout and estimate billable weight using your carrier rules.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Open Order Pick List

Turn active order lines into a bin-by-bin pick sheet and an order breakdown. Subtract fulfilled units, hold repeated line IDs and keep the original SKU strings intact.

[Read instructions](../skills/open-order-pick-list/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/open-order-pick-list)

### Example input

> Order A line 01 for SKU 007 at shelf X needs 2 units, with 1 already fulfilled. Order B line 01 for the same SKU and shelf needs 3, none fulfilled. A held order C asks for 4 more.

### What to check

Pick 4 from X for SKU 007, allocating 1 to A and 3 to B. Keep the 4 held units outside the pick total.

No stock checks, reservations or fulfillment actions. Resolve duplicate order-line pairs before picking.

## Split Receipt Audit

Match delivery lines to purchase-order lines and flag overages, shortfalls, unknown items and repeated receipt records. Keep separate order lines even when their item code matches.

[Read instructions](../skills/split-receipt-audit/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/split-receipt-audit)

### Example input

> PO P1 line A ordered 120 units of Q. Receipt R1 row 01 shows 45 accepted. R2 row 01 shows 38 more. R3 row 01 for 4 appears twice. Each row is a separate event unless repeated.

### What to check

Count 83 confirmed pieces. The provisional balance is 37 open. Hold both R3 rows until someone resolves the repeated event.

A comparison of supplied quantities only. It cannot determine payment, transfer title or verify the physical delivery.

## Carton Grid Check

See how many identical boxes fit in a rectangular carton with uniform rotations, required wall clearance and a specified upright rule. Compare the best arrangement with a simple volume bound.

[Read instructions](../skills/carton-grid-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/carton-grid-check)

### Example input

> Inside dimensions 30 × 20 × 12 cm. Unit exterior 10 × 5 × 6 cm. No clearance or spacing. Keep the 6 cm side vertical. Pack 49 pieces.

### What to check

A 3 × 4 × 2 grid holds 24, as does 6 × 2 × 2. The volume bound is also 24. Two full cartons and one last carton with 1 piece are needed.

Geometry only. Does not certify a shipment or search all mixed rotations. Check a physical sample.

## Parcel Weight Check

Apply a carrier divisor and billing increment to measured parcels. Compare actual weight with dimensional weight and see how rounding each parcel changes the total.

[Read instructions](../skills/parcel-weight-check/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/parcel-weight-check)

### Example input

> One parcel measures 40 × 30 × 25 cm and weighs 4 kg packed. Apply divisor 5000 cm³/kg and round the higher result up to a full kg. No minimum or length rounding.

### What to check

30,000 cm³ divided by 5,000 gives 6 kg. Dimensional weight exceeds the scale weight by 2 kg. Billable estimate is 6 kg under this example rule.

Checks one explicit rate rule per run. No live tariff, invoice adjustment or shipping label.
