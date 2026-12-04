# Checkout cancel/back navigation + empty-order defect - saucedemo.com, 4 Dec 2026

Follow-up session to the 3 Dec end-to-end checkout: cancel paths, form state
after cancel, browser back after completion. Found one real defect. Ran in
Chrome, desktop viewport, logged in as `standard_user`.

## Cancel and form-state checks (all PASS)

| # | Check | Expected | Actual | Status |
|---|-------|----------|--------|--------|
| 1 | Cancel on checkout step one (with "Abdul" typed in First Name) | Return to cart, items kept | cart.html, both items present, badge 2 | PASS |
| 2 | Re-enter checkout after cancelling | Cancelled form data not retained | First Name and Last Name empty | PASS |
| 3 | Cancel on checkout step two (overview) | Return to inventory, cart kept | inventory.html, badge 2 | PASS |
| 4 | Overview math for the 2-item cart (Backpack + Onesie) | 37.98 subtotal, 8% tax 3.0384 rounds to 3.04, total 41.02 | "$37.98 / $3.04 / $41.02" | PASS |

## DEFECT: empty orders can be completed, two ways

**Path A - browser back after a completed order.**

1. Complete a normal order (Finish on the overview, confirmation shown,
   cart cleared, badge gone).
2. Press the browser Back button.
3. The overview page (checkout-step-two.html) renders again, now with an
   empty cart: "Item total: $0", "Total: $0.00", no items listed - and the
   Finish button is still active.
4. Clicking Finish completes a second order: checkout-complete.html with
   "Thank you for your order!" for a $0.00, zero-item order.

**Path B - checkout with an empty cart from the start.**

1. With an empty cart, navigate straight to checkout-step-one.html.
2. Fill the form, Continue - no validation stops you; the overview shows
   "Item total: $0" with no error.

**Impact (if this were a real shop):** High. Phantom zero-value orders pollute
order data and fulfilment queues, and Path A is reachable by any user who
presses Back after ordering, not just someone probing the URL. Expected
behavior: step one and step two should redirect to the cart (or inventory)
when the cart is empty, and a completed order's overview should not be
re-submittable.

**Severity note:** file as one defect with two reproduction paths, since the
root cause is the same: no empty-cart guard on the checkout pages and no
server-side check at Finish.

## Session state left behind

Two demo orders completed (one real 2-item order, one empty $0 order used to
confirm Path A; no real payment involved). Cart empty, logged out at the end.
