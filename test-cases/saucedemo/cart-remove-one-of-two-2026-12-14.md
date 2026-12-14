# SauceDemo cart regression: remove one of two items

**Run:** 14 Dec 2026, desktop Chrome, public SauceDemo, demo account `standard_user`.
**Scope:** Whether removing one line changes only that product and keeps the cart badge and inventory controls in sync. No checkout or order was submitted.

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Start on Products | Cart is empty | Empty cart badge | Pass |
| Add Backpack and Bike Light, then open Cart | Badge shows 2; each line has quantity 1 | Backpack $29.99 and Bike Light $9.99, quantity 1 each; badge 2 | Pass |
| Remove only Backpack | Backpack disappears; Bike Light and its price stay; badge drops to 1 | Only the $9.99 Bike Light remained; badge 1 | Pass |
| Select Continue Shopping | Backpack can be added again; Bike Light remains selected; badge stays at 1 | Backpack showed Add to cart; Bike Light showed Remove; badge 1 | Pass |

**Result:** 4/4 checks passed. This is one two-item case on the standard account. It does not establish behavior for other accounts, browser refreshes, overlapping requests, or checkout totals.
