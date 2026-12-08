# Test estimation notes

Reference notes on estimating testing effort. This is a reference document,
not a record of a test run.

## Inputs to gather first

- Scope: which features, platforms, browsers and user roles.
- Change size and risk: new feature, bug fix, or refactor?
- Test types needed: functional, regression, exploratory, performance.
- Environment and data: is it ready, and who owns it?
- Known unknowns: unclear requirements, new tools, third-party systems.

## A simple method

1. List the test areas.
2. For each area, estimate design, execution and retest time.
3. Add time for defect reporting and retest, often 20 to 30 percent of
   execution time for a young feature.
4. Add a buffer for blockers, usually 10 to 20 percent.
5. Give a range (best case, likely, worst case), not one number.

## Common mistakes

- Counting only first execution and forgetting retests.
- Ignoring environment setup and test data.
- Estimating for the happy path only.
- Not saying what the estimate assumes. Write assumptions next to the number.

## When requirements change

Re-estimate. Tell the team what moved and by how much. A silent overrun is
worse than an early flag.

## Check against reality

After the release, compare the estimate with the actual time. Note where it
was off and why. That feedback makes the next estimate better.
