# Maintaining a regression suite

Reference guide, not a test run.

Start with the last release's results. Find the cases that took the most time, had unclear outcomes, or covered the same risk. Review those first rather than rewriting the whole suite.

| What you find | What to do |
| --- | --- |
| The feature was retired | Archive its cases and link to the removal decision. Check whether any supported version still needs them. |
| Two cases cover the same risk | Keep the clearer one. Preserve any distinct assertion before removing the duplicate. |
| A case rarely fails but guards a serious outcome | Keep it. A clean history alone is not a reason to drop a check for data loss or a broken checkout. |
| A case fails intermittently | Record the failure pattern. If you take it out of the release gate, assign an owner and a review date, and cover the risk manually until the test is reliable again. |
| A case takes too long | Look for expensive setup or overlap first. If it still needs time, run it less often and record what the fast suite no longer checks. |

## Choose when to run each check

- **Smoke, every build:** Can a user sign in, open the catalog, and add an item? Stop if a core path is broken.
- **Core regression, every release candidate:** Can the user remove an item, revisit the cart, and see the right item count and total? Include cases for recent fixes and expensive failures.
- **Extended regression, on a schedule or before a major release:** Broader browser, account, and data combinations, including slower checks that do not need to block every build.

For example, a cart smoke check can confirm the badge changes after Add to cart. The core suite should separately confirm that removing an item clears both the row and the badge, and that the item stays gone after leaving and reopening the cart. These checks answer different questions, even though both touch the cart.

## Record the decision

For each changed case, record the case ID, risk covered, decision, reason, owner, and next run. After the next release, compare runtime by tier and review missed defects against the cases you moved or removed. Restore coverage if the faster suite left a meaningful gap.
