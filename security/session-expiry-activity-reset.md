# Session QA: does activity extend the idle timeout?

Local reference fixture for an idle-timeout rule. It uses synthetic timestamps, not a live session. The example contract ends a session after 15 minutes with no authenticated request. A request resets the clock, and a request at the deadline keeps the session. At the deadline with no request, the session is over.

| Minutes after last activity | Request made | Expected signed in? |
| --- | --- | --- |
| 14 | No | Yes |
| 15 | Yes, at the deadline | Yes |
| 15 | No | No |
| 28, after one request at 14 | No | Yes |
| 29, after one request at 14 | No | No |
| 40, background sync every 5 minutes | Automatic requests | Yes, but flag it |

## Run the fixture

Save as `idle_session.py` and run `python3 idle_session.py`.

```python
LIMIT = 15


def check(last_activity, now, made_request=False):
    if made_request:
        last_activity = now
    return now - last_activity < LIMIT, last_activity


assert check(0, 14) == (True, 0)
assert check(0, 15, True) == (True, 15)
assert check(0, 15) == (False, 0)
ok, last = check(0, 14, True)
assert ok and last == 14
assert check(last, 28) == (True, 14)
assert check(last, 29) == (False, 14)
print('6 idle session checks passed')
```

The last table row is a judgement call, not a fixture check: a background sync that keeps a session alive should be reported to the product owner as a policy question. On a real build, test a background tab and a closed tab separately, and record the timestamp of the first rejected request.
