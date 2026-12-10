# error_user product detail page retest - 2026-12-10

Manual test session run on 2026-12-10 against saucedemo.com, desktop viewport, logged in as error_user. Real executed session. Extends the 29 Nov error_user retest (error-user-add-remove-retest-2026-11-29.md), which covered the inventory and cart pages; this session covers the product detail page, which had not been checked for this user.

## Background

- BR-004: add to cart fails for error_user on some products (inventory page).
- BR-005: remove fails for error_user on the inventory page; 29 Nov found the cart page remove path works.

Open question for today: do the detail page Add to cart / Remove buttons behave like the inventory page, like the cart page, or differently?

## Steps and results

| # | Step | Expected if detail page matches inventory page | Actual | Result |
|---|------|------------------------------------------------|--------|--------|
| 1 | Open Backpack detail page (id=4), click Add to cart | Works (Backpack add works on inventory) | Badge 1, button changed to Remove | PASS |
| 2 | Click Remove on the Backpack detail page | Fails (remove fails on inventory) | Badge stayed 1, button stayed Remove. Second click: same, no change | FAIL confirmed |
| 3 | Open Bolt T-Shirt detail page (id=1), click Add to cart | Fails (Bolt add fails on inventory) | Badge stayed 1, button stayed Add to cart | FAIL confirmed |
| 4 | Open cart page | Shows only the Backpack | Shows only the Backpack | PASS |
| 5 | Click Remove on the cart page | Works (29 Nov finding) | Cart emptied, badge cleared | PASS |

## Findings

- The detail page matches the inventory page, not the cart page: remove fails there (step 2), and the same per-product add failure applies (step 3).
- The add failures follow the product, not the page: Backpack adds fine from both inventory and detail, Bolt T-Shirt fails from both. That points to a per-product handler or data problem, not a page-level one.
- BR-005 is broader than recorded: remove fails on the product detail page as well as the inventory page. The cart page remains the only working remove path for error_user.
- Failed clicks give no feedback, same as noted on 29 Nov.

## Recommendation

Update BR-005 scope to include the product detail page. When the inventory button handler is fixed, retest the detail page in the same pass.

## Cleanup

Backpack removed via the cart page (the working path), cart verified empty, logged out. No leftover session state.
