# Smoke data: prove the cleanup actually ran

Runnable fixture for repeatable smoke runs. It uses a synthetic record store and no live environment. The example contract creates records with a unique run prefix and removes them at the end, and a rerun must start from the same counts it started with the first time.

| Step | Action | Expected record count for this run prefix |
| --- | --- | --- |
| 1 | Start run, create two records | 2 |
| 2 | Create one more | 3 |
| 3 | Cleanup for this run | 0 |
| 4 | Rerun, create one record | 1 |
| 5 | Cleanup with a stale prefix from the first run | 0 remaining, nothing deleted twice |

## Run the fixture

Save as `cleanup.py` and run `python3 cleanup.py`.

```python
store = {}


def create(prefix, name):
    key = f'{prefix}:{name}'
    store[key] = True
    return key


def count(prefix):
    return sum(1 for key in store if key.startswith(prefix + ':'))


def cleanup(prefix):
    removed = [key for key in list(store) if key.startswith(prefix + ':')]
    for key in removed:
        del store[key]
    return len(removed)


run = 'smoke-2026-12-30'
create(run, 'a')
create(run, 'b')
assert count(run) == 2
create(run, 'c')
assert count(run) == 3
assert cleanup(run) == 3
assert count(run) == 0
create(run, 'd')
assert count(run) == 1
assert cleanup('smoke-2026-12-29') == 0
assert count(run) == 1
assert cleanup(run) == 1
print('6 cleanup checks passed')
```

In a real environment, compare counts before and after with a query scoped to the run prefix, and keep the prefix in the run notes. Report leftover records as a finding with their IDs, not as a flaky test, since the next run's counts will be wrong because of them.
