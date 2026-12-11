# BR-008 retest and cross-profile cart remove comparison - 2026-12-11

Manual test session run on 2026-12-11 against saucedemo.com, desktop viewport. Real executed session. BR-008 itself notes that a cross-profile comparison session was planned; this is that session.

## Background

BR-008 (filed 14 Nov, standard_user): clicking Remove on the cart page made the row disappear but the item stayed in cart state - badge kept its count, the inventory button stayed "Remove", the item came back on re-navigation, and the click navigated away to /inventory.html uninvited. Severity High, status Open.

Later sessions found the cart-page remove working for error_user (29 Nov, 10 Dec), which made a same-day cross-profile retest worth running.

## Steps and results

### standard_user (BR-008 repro steps, same product: Onesie)

| # | Step | BR-008 behavior (14 Nov) | Today (11 Dec) |
|---|------|--------------------------|----------------|
| 1 | Add Onesie from inventory, badge 1, open /cart.html | Item listed | Item listed |
| 2 | Click Remove on the cart page | Row vanished, app jumped to /inventory.html, badge stayed 1 | Stayed on /cart.html, row gone, badge cleared |
| 3 | Re-check inventory button for Onesie | Still said "Remove" | Back to "Add to cart" |
| 4 | Re-navigate to /cart.html | Item back in cart | Cart EMPTY |

BR-008 does not reproduce. The cart-page remove now works end to end for standard_user.

### error_user (comparison, Backpack)

| # | Step | Result |
|---|------|--------|
| 1 | Add Backpack from inventory, badge 1 | PASS |
| 2 | Click Remove on the cart page | Row gone, badge cleared, stayed on /cart.html |
| 3 | Re-navigate away and back to /cart.html | Cart EMPTY |

Consistent with 29 Nov and 10 Dec: the cart-page remove path works for error_user too.

## Findings

- BR-008 no longer reproduces as of 11 Dec on either profile. The failure seen on 14 Nov was real and reproduced twice that day, so this is a change in behavior, not a bad original report.
- The cart-page remove now behaves identically across standard_user and error_user: row removed, badge cleared, no unwanted navigation, state persists across re-navigation.

## Recommendation

Mark BR-008 as fixed / cannot-reproduce with a pointer to this session, and close it after one more confirmation run in a few days. If it reappears, note the exact date, since a come-and-go defect usually means a deployment or data dependency rather than a stable code path.

## Cleanup

Both carts verified empty, both users logged out. No leftover session state.
