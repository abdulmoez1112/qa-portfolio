# Cart badge and product detail check - saucedemo.com, 8 Dec 2026

Ran in Chrome, desktop viewport, logged in as `standard_user` with an empty
cart. State read from the page after each action.

## Results

| # | Check | Expected | Actual | Status |
|---|-------|----------|--------|--------|
| 1 | Add Backpack from list | Badge 1, button becomes Remove | Badge 1, Remove | PASS |
| 2 | Add Bike Light, then Onesie | Badge 2, then 3 | 2, then 3 | PASS |
| 3 | Remove Bike Light from list | Badge 2, button back to Add to cart | 2, Add to cart | PASS |
| 4 | Open cart | Backpack $29.99 and Onesie $7.99, quantity 1 each, badge 2 | Matched | PASS |
| 5 | Continue Shopping, open Backpack detail | Detail page for Backpack, $29.99, button shows Remove | Matched (id=4) | PASS |
| 6 | Remove on detail page | Badge 1, button shows Add to cart | 1, Add to cart | PASS |
| 7 | Back to products | Inventory page, Backpack shows Add to cart | Matched | PASS |
| 8 | Open /inventory-item.html?id=999 | Clear not-found message | "ITEM NOT FOUND" page with a Back to products link | PASS |
| 9 | Not-found wording | Plain language for a shopper | Says "your call could not be completed as dialled", wording from a phone service | OBSERVED |

## Notes

- Cart state stayed in sync across list, cart and detail pages in every check.
- Check 9 is a content observation. The text reads like a telephone error, not
  a missing product. Worth a copy review, not a functional defect.
- Not covered: invalid id values other than 999, other user types, and what
  the cart shows after a price change.
- Cleanup: removed all items from the cart and logged out.
