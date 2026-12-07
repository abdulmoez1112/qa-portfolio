# Reviewing acceptance criteria before testing

Reference notes on checking a user story's acceptance criteria so the tests
you write are clear. This is a reference document, not a record of a test run.

## What good criteria look like

- Specific: names the action, the input and the expected result.
- Testable: you can say pass or fail without arguing.
- Single: one behavior per criterion.
- Complete enough: covers the unhappy path, not only the happy one.

Example of a weak criterion: "Checkout should be fast and easy."
Example of a stronger set:

- Given a cart with items, when the user enters a valid first name, last
  name and postal code, then the order overview is shown.
- Given an empty last name, when the user continues, then the message
  "Last Name is required" is shown and the user stays on the form.

## Questions to ask in review

1. What happens when the input is empty, too long, or in an odd format?
2. What happens for each user role?
3. What should the user see while it is loading, and when it fails?
4. What happens on Back, reload, or a second click?
5. Are numbers, rounding and currency stated exactly?
6. What is out of scope? Write it down so nobody assumes it.
7. Is anything vague: "fast", "easy", "appropriate", "etc."?

## Turning criteria into tests

- Write at least one test per criterion.
- Add negative and boundary tests the criteria did not mention, and mark them
  as your additions so the product owner can confirm them.
- Keep a link from each test back to its criterion. Gaps then show up quickly.

## Red flags

- Criteria that describe the implementation instead of the behavior.
- Two criteria that contradict each other.
- No criteria for errors.
- A story that cannot be tested without a missing environment or data.

Raise these before development ends. A question in review costs minutes;
the same question after release costs a defect.
