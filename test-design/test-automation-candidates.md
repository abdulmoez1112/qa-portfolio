# Choosing what to automate

Reference notes on deciding which tests are worth automating. This is a
reference document, not a record of a test run.

## Good candidates

- Stable flows that run on every build: login, checkout, search, signup.
- Regression checks you repeat by hand each release.
- Data-driven checks: the same steps with many inputs (boundary values,
  user roles, currencies).
- Checks that are slow or boring by hand and easy to get wrong by hand, such
  as order total math.
- Smoke tests that gate a deployment.

## Poor candidates

- Features that change every sprint. The script breaks faster than it pays back.
- One-off checks you will never repeat.
- Anything needing human judgment: visual polish, wording, "does this feel right".
- Exploratory testing. Automation checks what you already know to check.
- Flaky third-party flows (captchas, email delivery) without a controlled test double.

## A quick scoring approach

Score each candidate 1-3 on:

1. How often it runs
2. How stable the feature is
3. How costly a miss would be
4. How hard it is to do by hand

Automate high totals first. Revisit the list each quarter.

## Keeping automated tests useful

- Keep each test independent: own data, own setup, own cleanup.
- Prefer stable locators (ids, data-test attributes) over text or position.
- Fix or delete flaky tests quickly. A suite people do not trust gets ignored.
- Make failures readable: say what was expected, what happened, and where.
- Run the suite on every merge, not once a week.
- Track the maintenance cost. If a test breaks more than it catches, retire it.

## Common mistakes

- Automating the UI for everything when an API check would be faster and steadier.
- Treating a test count as a quality measure.
- Automating a broken manual process instead of fixing it first.
- Letting automation replace exploratory time entirely.
