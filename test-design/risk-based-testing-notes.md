# Risk-based testing notes

Reference notes on deciding what to test most when there is never enough
time to test everything. This is a reference document, not a record of a
test run.

## The core idea

Test effort should follow risk, not coverage. Risk = probability of failure
x impact of failure. A rarely used settings page and the payment flow both
have bugs; only one of them costs money every hour it is broken.

## A simple risk ranking that works

Score each area 1-3 on two questions:

1. **Impact if it breaks**: does it lose money, lose data, block a core
   journey, or create legal/security exposure? (3 = yes to any)
2. **Likelihood of breaking**: how often does this code change, how complex
   is it, how many integrations does it touch, how often has it broken
   before? (3 = changes often / complex / buggy history)

Multiply. Test 9s and 6s first and deepest; 1-2s get smoke coverage only.

## Where the input comes from

- **Usage data**: the most-visited pages and most-used features get weight
  even if they are simple.
- **Defect history**: modules with past bugs tend to keep having bugs.
- **Change frequency**: code touched every sprint beats untouched code for
  attention.
- **Developer opinion**: ask which area scares them. They usually know.
- **Business calendar**: test what matters this week (a sale event, a
  regulatory date), not just what matters in general.

## Applying it day to day

- New feature: test the happy path, then the failure modes of whatever it
  touches (payment, auth, data writes) before edge-case cosmetics.
- Regression before release: pick cases by risk ranking, not by running
  the whole suite. Keep a small "always run" set for the 9s.
- Bug fix: verify the fix, then test the neighboring functions the same
  code change plausibly touched.
- Time cut in half? Cut the low-risk tests, never the depth on high-risk
  ones. Report what was descoped by name.

## Making it defensible

Write the ranking down and get the team or product owner to agree to it.
Then "why didn't you test X" has an answer that is a decision, not an
oversight. Revisit the ranking when usage, architecture or the business
changes - a risk list from last year quietly goes stale.

## Common mistakes

- Equating risk-based with "only test the happy path of important things."
  High-risk areas need the deepest negative and boundary testing.
- Treating the ranking as permanent.
- Letting code coverage numbers substitute for risk judgment. 90% coverage
  of low-risk code is worth less than 50% coverage of the checkout.
- Skipping the conversation. The scoring is quick; the agreement is the
  point.
