# Reset App State menu check - saucedemo.com, 6 Dec 2026

Check of the "Reset App State" item in the side menu. Ran in Chrome, desktop
viewport, logged in as `standard_user`.

## Steps and results

| # | Step | Expected | Actual | Status |
|---|------|----------|--------|--------|
| 1 | Add Sauce Labs Backpack and Bike Light from inventory | Badge 2, both buttons say "Remove" | Badge 2, buttons "Remove", "Remove" | PASS |
| 2 | Open menu, click Reset App State | Badge clears, all buttons back to "Add to cart" | Badge cleared, but the first two buttons still said "Remove" | FAIL |
| 3 | Reload /inventory.html | All six buttons say "Add to cart" | All six "Add to cart", no badge | PASS |
| 4 | Open /cart.html | Empty cart | 0 items | PASS |

## Defect: button state is stale after Reset App State

Right after Reset App State the cart is empty (badge gone, cart page shows
0 items), but the inventory page keeps showing "Remove" on the two products
that were in the cart. The page only corrects itself after a reload.

Impact: a user sees "Remove" on an item that is not in the cart. Clicking it
does nothing useful and the page state no longer matches the data. Low to
medium severity, since the underlying cart is correct and a reload fixes it.

Suspected cause (a guess, not verified): the reset clears stored cart data
but the inventory page does not re-render its button state.

## Notes

- Not tested: Reset App State while on the cart page, or after a completed
  order.
- Session state: cart empty, logged out at the end.
