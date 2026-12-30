# Smoke suite: which failures should stop the run

Runnable local fixture for a release-day smoke suite. It uses synthetic check results and no live build. The example policy stops the run when a blocking check fails, because later checks depend on it, and continues past a non-blocking failure while recording it. A skipped check is not a pass.

| Scenario | Checks and results | Expected run state |
| --- | --- | --- |
| All pass | sign-in, search, cart, checkout pass | Passed, 4 run |
| Early blocker fails | sign-in fails, rest would pass | Stopped, 1 run, 3 skipped |
| Late blocker fails | sign-in, search, cart pass; checkout fails | Failed, 4 run, 0 skipped |
| Non-blocking failure | all four pass; recommendations widget fails | Failed checks recorded, 5 run |

## Run the fixture

Save as `smoke.py` and run `python3 smoke.py`.

```python
def run(results, blockers=('sign-in',)):
    ran, skipped, failures = [], [], []
    stopped = False
    for name, ok in results:
        if stopped:
            skipped.append(name)
            continue
        ran.append(name)
        if not ok:
            failures.append(name)
            if name in blockers:
                stopped = True
    return ran, skipped, failures


all_pass = [('sign-in', True), ('search', True), ('cart', True), ('checkout', True)]
assert run(all_pass) == (['sign-in', 'search', 'cart', 'checkout'], [], [])
early = [('sign-in', False), ('search', True), ('cart', True), ('checkout', True)]
assert run(early) == (['sign-in'], ['search', 'cart', 'checkout'], ['sign-in'])
late = [('sign-in', True), ('search', True), ('cart', True), ('checkout', False)]
assert run(late) == (['sign-in', 'search', 'cart', 'checkout'], [], ['checkout'])
soft = all_pass + [('recommendations', False)]
assert run(soft) == ([name for name, _ in soft], [], ['recommendations'])
print('4 smoke run-state checks passed')
```

On a real build, record the run state, the checks that ran, and the checks skipped, then report a blocked run separately from a failed check. A suite that reports "passed" with three skipped checks hides the blocker; check the skipped list before signing off.
