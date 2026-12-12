# visual_user list price to cart and checkout check - 2026-12-12

Manual test session run on 2026-12-12 against saucedemo.com, desktop viewport, logged in as visual_user. Real executed session. Follow-up to the 2 Dec session (visual-user-price-inconsistency-2026-12-02.md), which found all 6 inventory list prices wrong for visual_user but the detail page and cart correct when the item was added via the detail page. Today's open question: does the wrong list price leak into the cart or checkout when the item is added directly from the inventory list?

## Steps and results

| # | Step | Actual | Result |
|---|------|--------|--------|
| 1 | Log in as visual_user, read all 6 list prices | Backpack $57.83, Bike Light $93.94, Bolt T-Shirt $64.67, Fleece Jacket $99.23, Onesie $55.4, TAT T-Shirt (Red) $68.05 - all wrong vs the standard_user prices | FAIL (known) |
| 2 | Add Backpack directly from the inventory list | Badge 1 | PASS |
| 3 | Open cart page, read the Backpack price | $29.99 (correct) | PASS |
| 4 | Continue through checkout step one (valid names + postal code) | Reached checkout overview | PASS |
| 5 | Read overview: item price, item total, tax, total | $29.99, $29.99, tax $2.40, total $32.39 | PASS |
| 6 | Cancel checkout, empty cart, log out | Cart empty, badge cleared | Cleanup done |

## Findings

- The wrong list prices are display-only. Even adding straight from the list (not via the detail page) puts the correct price in the cart, and the checkout math (item total, 8% tax, total) is fully correct. The defect stops at the list rendering.
- New observation: the wrong prices are NOT stable. 2 Dec saw Backpack $90.81, Bike Light $93.9, Bolt $35.74, Fleece $70.86, Onesie $2.27, TAT $75.12. Today every value is different. The list prices look randomized per session or per load, not mapped to the wrong product. That changes the likely cause from "wrong data binding" to "garbage/random value injected at render time".
- The single-decimal formatting issue from 2 Dec persists: today's Onesie shows "$55.4" instead of "$55.40" (2 Dec: Bike Light "$93.9").

## Recommendation

- Keep the existing price findings open; add "values are non-deterministic across sessions" to the evidence.
- The impact assessment from 2 Dec stands but softens slightly: nothing wrong reaches the cart or the charge, so the harm is limited to browsing trust, not money.

## Cleanup

Checkout cancelled before any order was placed, cart emptied and verified, logged out. No leftover session state.
