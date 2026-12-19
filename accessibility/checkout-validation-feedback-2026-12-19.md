# SauceDemo checkout validation: which field needs fixing?

**Observation:** December 19, 2026, Chrome desktop, `standard_user`. Fill both names with synthetic values, leave the postal code blank, and click Continue. Compare the message, the field-level styling and the browser accessibility tree immediately after that one submission.

| Signal | What was observed | Why it matters |
| --- | --- | --- |
| Message text | `Error: Postal Code is required` | Names the missing field in words |
| Field-level styling | All three fields showed red underlines and X icons, including the two filled name fields | The visual cue disagrees with the text about which fields need correction |
| Focus | Focus remained on Continue | The user must find and return to the field to correct it |
| Error semantics | The error was exposed as an alert; the postal-code field had neither `aria-invalid` nor `aria-describedby` | There is an alert, but the inspected field did not explicitly expose its invalid state or an error description through those attributes |

## Suggested retest after a fix

1. Submit with exactly one missing field. Check that the visible invalid cue appears only on that field, and that the field's accessible error state identifies the same field.
2. Repeat with each of the other fields missing on its own. Verify the message changes to name the right field.
3. After a rejected submit, navigate with the keyboard and use a screen reader to confirm the alert is announced and the error is available again when returning to the field. If the product instead moves focus to an error summary, confirm that the summary takes the user to the field.
4. Fix the field and submit again. The stale error should clear and names that were already valid should not need to be entered again.

The visual finding and DOM observations come from one desktop run. Screen-reader announcements and keyboard-only recovery were not tested; this is not a compliance verdict.
