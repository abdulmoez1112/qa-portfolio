# Saucedemo menu navigation check - 2026-12-09

Manual test session run on 2026-12-09 against saucedemo.com (Swag Labs demo app), desktop viewport, signed in as standard_user. This file records a real executed session, not scripted cases.

## Scope

Hamburger menu behavior: menu contents, "All Items" navigation, "About" link target, "Reset App State" effect, and menu availability across pages.

## Steps and results

| # | Step | Expected | Actual | Result |
|---|------|----------|--------|--------|
| 1 | Open burger menu on the inventory page | Menu shows All Items, About, Reset App State, Logout | All four items present. All Items, Logout and Reset App State are buttons; About is a link | PASS |
| 2 | Inspect the About item | Links to the Sauce Labs site | About is a real link with href https://saucelabs.com/ (external). Not clicked, to keep the session | PASS |
| 3 | Add Sauce Labs Backpack to cart, open the cart page, open the menu there | Same menu available from the cart page | Menu opens with the same four items | PASS |
| 4 | Click All Items from the cart page | Returns to the inventory page; cart contents preserved | Navigated to /inventory.html; cart badge still 1, item still in cart | PASS |
| 5 | Click Reset App State with 1 item in cart | Cart empties, badge clears | Badge cleared; opened the cart page and verified it is EMPTY | PASS |
| 6 | Re-check the inventory buttons right after the reset (before leaving the page) | All buttons read "Add to cart" | Backpack button still read "Remove" until the page was left and re-rendered | Known issue, see notes |

## Notes

- The menu is identical on the inventory and cart pages; it is a global control, not page-scoped.
- About is the only menu entry that leaves the app, and it is the only one implemented as a link. The other three are JS-driven buttons.
- Step 6 re-observed the stale "Remove" button label already documented on 2026-12-06 (reset-app-state-stale-buttons-2026-12-06.md). The underlying state is correct (cart genuinely empty); only the button label fails to refresh. Not a new defect.
- Consistent with earlier keyboard findings (BR-009, BR-010), the menu entries being buttons means keyboard focus handling depends on custom JS; worth a dedicated keyboard pass on the menu in a future session.

## Cleanup

Cart emptied via Reset App State, verified empty, then logged out. No leftover session state.
