# Cart session-boundary check - 2026-12-15

Executed functional test log. SauceDemo (https://www.saucedemo.com/), desktop Chrome in a persistent cloud browser profile. Accounts: standard_user and visual_user. Run on 15 Dec 2026, about 18:49-18:51 PKT.

## Scope

How cart state behaves at session boundaries: fresh login, page reload, logout and login again, and a switch to a different account. Refresh behavior was not covered by the 2026-12-14 run and is established here. Bounds: one browser profile, two accounts, standard demo data. No checkout submitted in this log.

## Steps and results

| # | Step | Expected | Actual | Result |
|---|------|----------|--------|--------|
| 1 | Log in as standard_user (fresh login page shown) | Cart reflects any persisted state consistently | Badge already 1: Sauce Labs Bike Light carried over from the 2026-12-14 session in the same browser profile | PASS, persistence observed |
| 2 | Add Sauce Labs Backpack from the inventory list | Badge 2, both items show Remove | Badge 2, Backpack and Bike Light both show Remove | PASS |
| 3 | Reload the inventory page | Badge and item buttons unchanged | Badge 2, both Remove buttons unchanged | PASS |
| 4 | Log out via the menu, log in again as standard_user | Cart retained or cleared in a consistent way | Badge 2; cart page shows Bike Light $9.99 qty 1 and Backpack $29.99 qty 1 | PASS, cart survives logout and login |
| 5 | Log out, log in as visual_user (a different account) | Cart scoped to the account | Badge still 2 with the same two items at their standard prices ($9.99, $29.99) | Observation, see below |

## Observation: cart is not scoped to the account

Within this browser profile the cart contents carried from standard_user into a visual_user login. In a real store this would be a serious cross-account data leak. On SauceDemo the cart is demo data kept in the browser rather than per account on a server, so this is recorded as a behavior note about the demo app, not filed as a defect. Not verified against a fresh browser profile or an incognito window.

## End state

Signed out. The profile cart holds Backpack and Bike Light (badge 2) for the next session. Evidence screenshot of the cart page after step 4 (badge 2, Bike Light $9.99, Backpack $29.99) was captured during the run and reviewed visually.
