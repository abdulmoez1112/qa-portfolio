# End-to-end checkout with order math verification - saucedemo.com, 3 Dec 2026

Full purchase flow as `standard_user`, with the order totals verified by
hand against the item prices. Ran in Chrome, desktop viewport.

## Flow and results

| # | Step | Expected | Actual | Status |
|---|------|----------|--------|--------|
| 1 | Login as standard_user | Lands on /inventory.html | Matched | PASS |
| 2 | Add Backpack, Bike Light, Bolt T-Shirt from inventory | Badge counts 1, 2, 3 | Badge showed 3 | PASS |
| 3 | Open checkout step one, fill Abdul / Moez / 60000 | Fields retain exactly what was typed | Read back: Abdul / Moez / 60000 | PASS |
| 4 | Continue to overview | /checkout-step-two.html with 3 items | Matched | PASS |
| 5 | Item total on overview | 29.99 + 9.99 + 15.99 = $55.97 | "Item total: $55.97" | PASS |
| 6 | Tax | 8% of 55.97 = 4.4776, rounds to $4.48 | "Tax: $4.48" | PASS |
| 7 | Total | 55.97 + 4.48 = $60.45 | "Total: $60.45" | PASS |
| 8 | Finish | Confirmation page | /checkout-complete.html, "Thank you for your order!" | PASS |
| 9 | Cart after order | Badge cleared, cart reset | Badge gone; inventory shows all 6 "Add to cart" buttons again | PASS |

## Notes

- Tax rate observed: $4.48 on $55.97 is consistent with exactly 8%, rounded
  half-up to the cent. Good value for boundary testing: a subtotal where
  the 8% tax lands exactly on a half-cent boundary (e.g. item total ending
  so that tax = x.xx5) would show which rounding rule the app really uses.
- Checkout completed cleanly as standard_user, in contrast to the 30 Nov
  finding that problem_user cannot get past step one at all (BR-003).
- The confirmation copy ("arrive just as fast as the pony can get there")
  is obviously demo text, but in a real shop the confirmation page is worth
  checking for the order number, delivery estimate and a working "back
  home" path - none of which exist here.
- Session state left behind: order completed on the demo site (no real
  payment involved), logged out at the end.

## Follow-up ideas

- Repeat the math check with items whose prices produce a half-cent tax
  boundary to pin down the rounding rule.
- Verify Cancel on step one and step two returns cleanly without clearing
  the cart.
- Check the back button after completion: does it reshow the overview with
  a stale total?
