# SauceDemo checkout: recover from a missing postal code

**Run:** December 19, 2026, Chrome desktop, SauceDemo `standard_user`. The cart contained one Bike Light and one Backpack at the start. All checkout input was synthetic. Stopped at the overview without clicking Finish.

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Continue with first and last name filled, postal code empty | Stay on the information step and identify the missing field | Stayed on the step; message said `Error: Postal Code is required` | Pass |
| Inspect the two names after validation | Both entered values remain available for correction | Both names were retained | Pass |
| Fill only the postal code and continue | Open the overview without re-entering the names | Opened Checkout: Overview | Pass |
| Compare overview to the initial cart | Same two products, with badge showing 2 | Bike Light and Backpack both present; badge showed 2 | Pass |

The [November 12 validation run](checkout-form-validation-session-2026-11-12.md) already established the required-field message. This retest goes one step further: it checks that editing only the missing field lets the same basket reach the overview.

## Reproduce

1. Sign in to the public practice site and put one Bike Light and one Backpack in the cart if they are not already present. Open checkout.
2. Use `Casey` and `Example` as names, leave the postal code empty and select Continue. Check the route, error message and the retained values.
3. Enter `12345` in the postal-code field and select Continue again. Compare the overview items with the basket. Stop there.

The overview showed item subtotal $39.98, tax $3.20 and total $43.18. This run did not test the tax rule, postal-code formats, completing orders or restoring form state after closing the page.
