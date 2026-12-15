# visual_user list price vs cart and checkout - follow-up 2026-12-15

Executed follow-up to the 2026-12-12 visual_user list-price finding and the 2026-12-02 visual price note. SauceDemo (https://www.saucedemo.com/), desktop Chrome, same cloud browser profile as the 2026-12-15 session-boundary log. Question: does the wrong visual_user list price flow into the cart and the checkout totals? No order was placed; checkout stopped at Overview and was cancelled.

## Results

1. List prices under visual_user are still wrong, and unstable:
   - Backpack showed $77.23 (standard $29.99; the 2026-12-12 run saw $57.83).
   - Bike Light $3.92 (standard $9.99), Fleece Jacket $43.71 (standard $49.99), Onesie $52.99 (standard $7.99), red T-Shirt $46.24 (standard $15.99).
   - Bolt T-Shirt showed three different values within one session: $14.31, then $61.01, then $40.24 (standard $15.99).
2. Items added earlier under standard_user kept their standard prices in the cart under visual_user ($9.99 and $29.99).
3. Probe: Bolt T-Shirt added while the list displayed $61.01 landed in the cart at $15.99, the standard catalog price, not the displayed price.
4. Checkout Overview under visual_user with 3 items: Bike Light $9.99, Backpack $29.99, Bolt T-Shirt $15.99. Item total $55.97, tax $4.48, total $60.45. Tax math checks: 8 percent of 55.97 is 4.4776, shown as 4.48. PASS.
5. Checkout cancelled from the Overview page. No order submitted.

## Conclusion

The visual_user price corruption is confined to the product-list display. Cart and checkout used the standard catalog prices and the totals were correct. As observed, the defect is a misleading display with no wrong charge in this bounded flow. Bounds: one session, one browser, three items taken through Overview only; product detail pages and the order-complete step were not covered today. Evidence screenshot of the Overview page was captured during the run and reviewed visually.
