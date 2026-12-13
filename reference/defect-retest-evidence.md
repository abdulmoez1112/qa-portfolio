# Defect retest evidence

Reference for deciding what a manual retest supports. The examples are hypothetical, not test results.

## Check the original symptom before widening coverage

1. Record the build or release if visible. If it isn't visible, record the URL and date and write "build unknown."
2. Start from the original report's account type, item, initial state and route. Change one condition at a time and record the change.
3. Prove that the setup took effect before acting. For a cart retest, name the item in the cart and record the badge count.
4. Check the immediate result and the result after revisiting. Capture the current page, row, badge and inventory control if they are part of the reported symptom.
5. Restore the starting state. Keep cleanup separate from the outcome so it cannot hide a failed step.

## Record the result as narrowly as the evidence allows

| What happened | What to record |
| --- | --- |
| The reported symptom appeared with the original setup | Reproduced. Attach the smallest sequence that shows the contradiction. |
| The original setup was confirmed and every expected check passed | Not reproduced on this run. Include the number of attempts and exact conditions. |
| The required profile, feature or starting state was unavailable | Blocked. Name the missing condition. Do not call it a pass. |
| One view updated but a second view still showed stale state | Record both views and their sequence. Do not infer which layer failed. |

A disappearing row alone is weak evidence if the original report says it returns on revisit. A working Remove button on a different page is a useful comparison, but it does not replace the original route.

## Before changing defect status

A passing retest without a known build change is evidence of current behavior, not proof of a specific fix. Follow the team's closure rule, link the original report and retest, and list which conditions stayed untested. For intermittent failures, retain the number of attempts and the observed outcomes instead of reporting a blanket pass.
