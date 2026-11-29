# error_user add/remove retest - saucedemo.com, 29 Nov 2026

Retest of the known add-to-cart and remove issues for `error_user`
(BR-004, BR-005), plus one new distinction between the inventory page
and the cart page. Ran in Chrome, desktop viewport, logged in as `error_user`.

## Results: Add to cart from the inventory page

| Product | Result |
|---------|--------|
| Sauce Labs Backpack | Added, badge 1 |
| Sauce Labs Bike Light | Added, badge 2 |
| Sauce Labs Bolt T-Shirt | FAILED - badge stayed 2, button stayed "Add to cart" |
| Sauce Labs Fleece Jacket | FAILED - badge stayed 2, button stayed "Add to cart" |
| Sauce Labs Onesie | Added, badge 3 |
| Test.allTheThings() T-Shirt (Red) | FAILED - badge stayed 3, button stayed "Add to cart" |

Add to cart fails for 3 of 6 products. Confirms BR-004 is still open.

## Results: Remove from the inventory page

With Backpack, Bike Light and Onesie in the cart (badge 3):

| Item | Result |
|------|--------|
| Backpack | FAILED - badge stayed 3, button stayed "Remove" |
| Bike Light | FAILED - badge stayed 3, button stayed "Remove" |
| Onesie | FAILED - badge stayed 3, button stayed "Remove" |

Remove fails for every in-cart item on the inventory page. Confirms BR-005
is still open, and it is broader than a single product.

## New observation: remove works from the cart page

On cart.html the same three items were listed correctly, and the Remove
buttons there worked: removing the Backpack dropped the badge from 3 to 2,
and the remaining two items also removed cleanly until the cart was empty.

So for `error_user` the defect is specific to the inventory page buttons;
the cart page remove path is functional. That narrows the suspected cause
to the inventory button handler rather than the cart state itself, which is
useful for whoever picks up BR-005.

## Related observations

- Fresh login for `error_user` started with an empty cart. The leftover
  Backpack seen on 28 Nov was under `standard_user`, so the cart
  persistence noted yesterday is per user, not shared across users.
- Failed add/remove clicks give no error message or visual feedback. The
  click is simply ignored. For a real app this would also be a UX defect:
  an action that does nothing should say so.

## Session state left behind

Cart emptied and logged out at the end of the session.
