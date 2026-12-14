# Cart state invariants: a test design guide

A cart can show the right count and still hold the wrong items. Start with a small cart whose expected state you can calculate by hand. Check the item identities and quantities before trusting a badge or total.

## Define the rules first

- **Identity:** Adding or removing one product does not change an unrelated line. Match on the variant or SKU, not the display name alone.
- **Count:** Confirm whether the badge counts units or distinct lines. Two units on one line plus one unit on another should show 3 for a unit count or 2 for a line count.
- **Totals:** Compare line quantity times unit price to the displayed subtotal. Track tax, discounts, shipping, and rounding separately according to the product requirements.
- **Navigation:** Compare cart lines, badge, and product controls after watching the change complete and after revisiting the page. Check reload or sign-in separately when the product promises persistence.

## Worked example

Start with one blue shirt at $20.00 and one black hat at $10.00. Remove only the shirt. Expect the hat at quantity 1 and a $10.00 merchandise subtotal before other adjustments. If the badge says 1 but the shirt remains, report a wrong-item change, not a count bug. If the hat remains and only the badge says 2, record which page showed the stale count and whether revisiting changed it.

For the next pass, repeat with two variants that share a name, then with a quantity greater than one. Change one condition per run and record expected and actual state separately for each surface. Mark cases not run as planned, not passed.
