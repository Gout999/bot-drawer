# Photo Delivery Desk

Map client favorites to source files, align a second camera with one reference shot, compare required exports to delivered filenames and check the spread count of a photo book.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Proof to Original

Map a list of proof filenames back to original photos through a supplied rename log. Catch repeated picks, duplicate proof names and several proofs pointing to one source.

[Read instructions](../skills/proof-to-original/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/proof-to-original)

### Example input

> Picks are J-04.jpg, J-07.jpg and J-04.jpg again. J-04.jpg maps to A/0007.CR3. J-07.jpg maps to both A/0010.CR3 and B/0010.CR3.

### What to check

Three requests, two unique proofs. Queue A/0007.CR3 once. Hold J-07.jpg for the shoot identifier and note the repeated J-04.jpg request.

Requires explicit mapping. Filenames do not verify file content, edits or physical availability.

## Camera Clock Match

Estimate a constant camera offset from a shared event and apply it to a set of photo timestamps. Cross midnight correctly and test a second observation for clock drift.

[Read instructions](../skills/camera-clock-match/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/camera-clock-match)

### Example input

> Camera B shows 2027-01-31 23:59:50 when reference A shows 2027-02-01 00:00:10. B photo L has capture time 2027-01-31 23:59:55 in the same time zone.

### What to check

Apply +20 seconds to B. Photo L moves to 2027-02-01 00:00:15. Check another pair before correcting the full set.

A preview for one camera at a time. No metadata writes, time zone conversion or automatic daylight-saving correction.

## Gallery Manifest

Compare a promised filename list with an actual gallery export. Identify missing files, unexpected extras, repeated entries and similar names that need a closer look.

[Read instructions](../skills/gallery-manifest/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/gallery-manifest)

### Example input

> Expected print/001.jpg, print/002.jpg and web/001.jpg. Actual print/001.jpg, print/002.JPG and web/002.jpg. Compare paths case-sensitively.

### What to check

There is one exact match. Two planned paths are absent and two actual paths are extra. Flag print/002.JPG as a case-only candidate and check that web/002.jpg belongs to this delivery.

Path comparison only. No image or backup integrity tests, deletions or file transfers.

## Album Spread Budget

Budget images across hero spreads, storytelling spreads and chapter breaks. Show exactly how many picks need moving or how many extra spreads the design would take.

[Read instructions](../skills/album-spread-budget/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/album-spread-budget)

### Example input

> Fourteen usable spreads include two single-image heroes. Other spreads hold up to three images each. There are 42 chosen images including the two heroes. Extra spreads can be added individually.

### What to check

Capacity is 2 + 12 × 3 = 38. Remove four selections or add two flexible spreads, producing 16 total spreads and space for 44 images.

Checks count constraints, not image quality, print economics or visual composition. Confirm the printer’s rules.
