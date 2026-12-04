# Offline and network-condition testing notes

Reference notes on testing how a web or mobile app behaves when the network
is slow, unstable or gone. This is a reference document, not a record of a
test run.

## Why this deserves its own pass

Most testing happens on fast, stable office or home Wi-Fi. Real users are on
trains, lifts, bad mobile data and hotel networks. Apps that work perfectly
in the lab often lose data or corrupt state on a flaky connection.

## The conditions to simulate

Dev tools (Network tab) and mobile emulators can simulate all of these:

- **Offline completely** - airplane mode.
- **Slow** - Slow 3G preset, or custom ~400 ms latency.
- **Dropping mid-action** - go offline WHILE a request is in flight, not
  before it. This is the one that finds the worst bugs.
- **Intermittent** - toggle offline/online repeatedly during a flow.

## What to check in each condition

### Before sending (offline already)

- Does the app say it is offline, or does it let the user fill a long form
  and only fail on submit?
- Read-only content: is previously loaded data still viewable, or does
  everything vanish behind an error screen?

### During an action (drop mid-request)

- Submit a form / place an order / send a message, and kill the network
  while the spinner runs. Then:
  - Does the user get a clear failure message, or an infinite spinner?
  - When the network returns, can they retry - and does retrying create a
    DUPLICATE (two orders, two messages, double charge)? Duplicate-on-retry
    is the classic high-severity finding here.
  - Is the locally entered data still there to retry with, or lost?

### Recovery

- After reconnecting, does the app recover on its own or need a manual
  refresh? Does it resync queued changes?
- If the app has offline queueing (drafts, outbox), verify the queue order
  and that sent items are marked sent exactly once.

## Specific things to hunt

- **Double-submit**: hammer the submit button on a slow connection. One
  order or several? The button should disable after the first tap.
- **Stale state**: load a page, go offline, change the same data elsewhere
  (another tab/device), come back online and save. What wins? Silent
  overwrite of someone else's change is a finding.
- **Timeouts**: does the app have any? An API call that spins forever on
  bad Wi-Fi is a defect even if everything eventually works on good Wi-Fi.
- **Cached secrets**: offline mode should not expose data that the logged-out
  or expired session should no longer show.

## Reporting

Always state: the exact network condition (preset or latency/loss numbers),
the action in flight, what the user saw, and what the data looked like
afterwards (duplicate? lost? corrupted?). Screenshots of the stuck spinner
plus the final state tell the story.

## Tooling note

Browser dev tools throttling is enough for a first pass. For deeper work
(packet loss, jitter, switching networks mid-flow on real devices) tools
like a proxy-based network conditioner exist, but that is usually a joint
exercise with developers rather than solo QA.
