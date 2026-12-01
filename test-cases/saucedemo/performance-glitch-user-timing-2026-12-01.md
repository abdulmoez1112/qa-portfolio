# performance_glitch_user timing comparison - saucedemo.com, 1 Dec 2026

Short performance spot check comparing `performance_glitch_user` with
`standard_user`. Ran in Chrome, desktop viewport. Timings measured in the
browser with performance.now(), from the login click / navigation start
until the 6 inventory items were rendered. Single run per measurement, so
treat the numbers as indicative, not benchmark-grade.

## Results

| Action | standard_user | performance_glitch_user | Ratio |
|--------|---------------|-------------------------|-------|
| Login click to inventory rendered | 1554 ms | 6084 ms | 3.9x slower |
| Reload of /inventory.html to items rendered | 977 ms | 5958 ms | 6.1x slower |

Both runs rendered all 6 items eventually; nothing failed functionally. The
defect is purely the added delay, roughly 4.5 to 5 seconds per page load for
performance_glitch_user.

## Assessment

A consistent multi-second delay on every page load is the intended behavior
of this demo account, but measured against a real performance budget it
would fail common thresholds:

- Google's "good" LCP target is under 2.5 s; ~6 s to content is more than
  double that.
- A 5 s delay on every interaction compounds across a checkout flow of
  several pages and is a known driver of cart abandonment.

If this were a real shop, this would be a High severity performance defect
worth profiling (server response time vs client-side delay; the reload
numbers suggest the delay applies to full page loads too, not only the
login API call).

## Method notes and limitations

- One run per measurement; network jitter on my side is included in the
  numbers, but the ~4.5 s gap is far larger than typical jitter.
- Same browser, same machine, same network for both users, back to back,
  so the comparison is fair even if the absolute numbers are not portable.
- Session state left behind: logged out at the end; no cart changes made.
