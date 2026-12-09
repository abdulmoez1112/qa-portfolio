# Bug triage notes

Reference notes on running bug triage. This is a reference document, not a test run.

## What triage is for

Triage decides what happens to each open bug: fix now, fix later, or close. Without it the backlog grows and real blockers sit next to noise. The goal of a triage pass is that every open bug has an owner, a priority, and a next step.

## Inputs

- New bugs since the last pass (from testers, support, monitoring, users)
- Reopened bugs and bugs bounced back as "not fixed"
- Aging bugs with no activity
- Duplicate candidates

## Who attends

Keep it small: QA lead (or the tester who filed most of them), a dev lead who can estimate, and a product voice who can judge business impact. More than 4-5 people slows it down.

## Per-bug decisions

For each bug, decide:

1. **Valid?** Reproducible, or enough evidence to keep. If not, close as cannot-reproduce or not-a-bug with a note why.
2. **Duplicate?** Search before triage, not during. Link duplicates to the original and close the newer one, unless the newer report has better repro steps, then merge the other way.
3. **Severity vs priority.** Severity is technical impact (crash, data loss, cosmetic). Priority is when to fix it. A cosmetic bug on the payment page can outrank a crash in an admin corner. See severity-vs-priority-guide.md.
4. **Owner and target.** Assign a named owner and a target release or sprint. "Someone, sometime" means never.
5. **Missing info?** Send back to the reporter with a specific request (environment, steps, evidence). Set a date to close if no reply.

## Rules of thumb

- Timebox: a few minutes per bug. If a bug needs real debugging, park it and move on; triage is not diagnosis.
- Age matters: a bug untouched for 30+ days needs a decision, even if the decision is "won't fix".
- Won't-fix is a valid outcome. Record the reason so it does not get re-filed next cycle.
- Watch reopen counts. Bugs that bounce between QA and dev usually have a spec gap, not a coding gap.
- Track a simple escape measure: bugs found in production that triage had ranked low. If that number climbs, the severity rubric needs adjusting.

## Simple state flow

New -> Triaged -> In progress -> Fixed -> Verified -> Closed, with side exits to Duplicate, Cannot reproduce, and Won't fix. Keep the states few; every extra state is a place bugs go to sleep.
