# BR-008 retest: Sauce Labs Onesie cart removal

- Run date: 2026-12-13 (PKT)
- Environment: [SauceDemo](https://www.saucedemo.com/), desktop Chrome; build not identified
- Profile: `standard_user`; starting cart empty
- Result: **Not reproduced in one attempt** using the original profile, product and removal route

Original report: [BR-008](../../bug-reports/saucedemo/BR-008-cart-page-remove-visual-only.md). On Nov 14, cart-page Remove was reported to send the user back to inventory and leave the item in the cart. This retest checks the same path.

| Step | Expected | Observed |
| --- | --- | --- |
| Add Sauce Labs Onesie from inventory, then open the cart | Badge shows 1; cart shows the Onesie with quantity 1 | Badge showed 1 and the row showed quantity 1 |
| Click Remove on the Onesie row from the cart page | Stay on the cart page; row disappears and badge clears | Stayed on `/cart.html`; the row disappeared and the cart control indicated empty |
| Click Continue Shopping | Inventory shows Add to cart for the Onesie and no badge count | Onesie showed Add to cart; cart control still indicated empty |
| Open the cart again | The Onesie does not come back | Cart stayed empty with no Onesie row |

This is consistent with the [Dec 11 retest](br-008-retest-cart-remove-comparison-2026-12-11.md), but it does not establish what changed or rule out intermittent behavior. No other products, profiles, browsers or backend state were checked in this run. The cart was left empty and the demo account was logged out. Checkout was not used. The original bug report was not changed.
