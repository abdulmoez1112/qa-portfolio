# visual_user price inconsistency - saucedemo.com, 2 Dec 2026

Spot check of `visual_user` after the earlier user-specific retests. Focus:
product prices across views. Ran in Chrome, desktop viewport, logged in as
`visual_user`.

## Finding: inventory list prices are wrong, detail and cart prices are right

Prices on the inventory list, compared with the prices standard_user sees:

| Product | List price (visual_user) | Expected (standard_user) |
|---------|--------------------------|--------------------------|
| Sauce Labs Backpack | $90.81 | $29.99 |
| Sauce Labs Bike Light | $93.9 | $9.99 |
| Sauce Labs Bolt T-Shirt | $35.74 | $15.99 |
| Sauce Labs Fleece Jacket | $70.86 | $49.99 |
| Sauce Labs Onesie | $2.27 | $7.99 |
| Test.allTheThings() T-Shirt (Red) | $75.12 | $15.99 |

Every one of the 6 list prices is wrong. But:

- Backpack product detail page shows the correct $29.99.
- Cart page (after adding the Backpack from the detail page) shows the
  correct $29.99.

So the wrong values are specific to the inventory list rendering for
visual_user; the underlying price data used by the detail page and cart is
correct. A shopper browsing the list would see nonsense prices, but the
price that actually reaches the cart (at least via the detail page) is right.

## Secondary issue: price formatting

The Bike Light list price renders as "$93.9" with a single decimal digit.
Money values should always render with two decimals ("$93.90"), independent
of the wrong-amount issue.

## Severity assessment (if this were a real shop)

High. Wrong prices on the main browsing view directly affect buying
decisions: the Backpack appears to cost 3x its real price and the Onesie
less than a third. Even with the correct amount charged at checkout, the
displayed price mismatch is a consumer-trust and potentially legal issue.

## Notes

- This appears to be new coverage: BR-006 (prices change on reload,
  visual_user) is related but distinct. BR-006 describes prices changing
  between reloads; this session shows list prices that differ from
  standard_user's and disagree with the detail page on the same load.
- Session state left behind: cart emptied and logged out at the end.
