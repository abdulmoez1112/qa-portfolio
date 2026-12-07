# Price sort verification - saucedemo.com, 7 Dec 2026

Check of the two price sort options on the inventory page. Ran in Chrome,
desktop viewport, logged in as `standard_user`. Order read from the page
after each change.

## Default list (Name A to Z)

Backpack $29.99, Bike Light $9.99, Bolt T-Shirt $15.99, Fleece Jacket $49.99,
Onesie $7.99, Test.allTheThings() T-Shirt (Red) $15.99.

## Results

| # | Check | Expected | Actual | Status |
|---|-------|----------|--------|--------|
| 1 | Dropdown options | Four: name A-Z, Z-A, price low-high, high-low | Exactly those four | PASS |
| 2 | Price (low to high) | 7.99, 9.99, 15.99, 15.99, 29.99, 49.99 | Matched | PASS |
| 3 | Price (high to low) | 49.99, 29.99, 15.99, 15.99, 9.99, 7.99 | Matched | PASS |
| 4 | Tie at $15.99 (Bolt T-Shirt and Test.allTheThings() T-Shirt) | Consistent, documented tie order | Bolt T-Shirt listed first in both directions | OBSERVED |
| 5 | Reload /inventory.html after sorting | Sort choice either kept or reset, consistently | Reset to Name (A to Z) | OBSERVED |

## Notes

- The two sorts are numeric, not text. A text sort would put $49.99 and
  $9.99 in the wrong places, so that is a good sign.
- Tie order (check 4): the tied items keep their original relative order in
  both directions. In high-to-low a reversed list would show the Test
  T-Shirt first. This is normal for a stable sort, but there is no stated
  rule, so it is worth a requirement question if tie order matters.
- Sort not kept on reload (check 5): a shopper who sorts, opens a product
  and comes back may lose their sort. Raised as a usability observation, not
  a defect, because no requirement says it should persist.
- Not covered: sorting while items are in the cart, and sorting for the
  other user types (problem_user and visual_user have known list issues).
- Session state: logged out at the end, no cart changes.
