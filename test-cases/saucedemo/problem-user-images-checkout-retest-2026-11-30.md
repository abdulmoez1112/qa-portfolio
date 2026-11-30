# problem_user retest: images and checkout fields - saucedemo.com, 30 Nov 2026

Retest of two open bug reports for `problem_user`: BR-002 (wrong product
images) and BR-003 (last name field overwrites first name). Ran in Chrome,
desktop viewport, logged in as `problem_user`.

## BR-002 retest: product images

Expected: each of the 6 products shows its own image.

Actual: every one of the 6 inventory images loads the same file,
`/assets/sl-404-Cq1a9k9X.jpg`, a placeholder. No product shows its real image.

| Product | Image src |
|---------|-----------|
| Sauce Labs Backpack | /assets/sl-404-Cq1a9k9X.jpg |
| Sauce Labs Bike Light | /assets/sl-404-Cq1a9k9X.jpg |
| Sauce Labs Bolt T-Shirt | /assets/sl-404-Cq1a9k9X.jpg |
| Sauce Labs Fleece Jacket | /assets/sl-404-Cq1a9k9X.jpg |
| Sauce Labs Onesie | /assets/sl-404-Cq1a9k9X.jpg |
| Test.allTheThings() T-Shirt (Red) | /assets/sl-404-Cq1a9k9X.jpg |

BR-002 is still open and affects all products, not just some. The file name
sl-404 suggests the per-user image set for problem_user is simply missing and
falls back to a placeholder.

## BR-003 retest: checkout name fields

Steps: add Sauce Labs Backpack to cart (add worked, badge 1), open
checkout-step-one.html, type into the three fields in order.

Typed:

- First Name: Abdul
- Last Name: Moez
- Zip/Postal Code: 60000

Read back from the fields after typing:

- First Name: `z`
- Last Name: (empty)
- Zip/Postal Code: `60000`

So keystrokes intended for the Last Name field landed in the First Name
field instead, replacing its contents character by character until only the
final "z" remained. The Last Name field never received any input.

Pressing Continue then failed validation with "Error: Last Name is
required", so checkout cannot be completed as `problem_user` through the
normal UI. BR-003 is still open, and its impact is higher than a cosmetic
field bug: it blocks the checkout flow entirely for this user.

## Notes

- Add to cart worked for the Backpack under problem_user in this session,
  unlike the error_user failures retested on 29 Nov. The two accounts have
  different defect sets.
- Session state left behind: cart emptied and logged out at the end.
