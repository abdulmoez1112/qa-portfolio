# Export QA: freeze rows when the job is accepted

Local reference model for a report that promises a snapshot at submission. It uses synthetic rows and makes no network calls. Some exports deliberately read current data when the worker starts; confirm which promise applies before using these expectations.

| Change before the worker starts | Expected accepted snapshot |
| --- | --- |
| Matching row edited | Original value |
| Matching row deleted | Original row still present |
| New matching row inserted | New row absent |
| Nonmatching row moved into the filter | Moved row absent |

## Run the fixture

Save as `export_snapshot.py` and run `python3 export_snapshot.py`.

```python
rows = {'A': ['north', 5], 'B': ['north', 7], 'C': ['south', 9]}


def accept_snapshot(source, region):
    return tuple(sorted((key, score) for key, (group, score) in source.items()
                        if group == region))


accepted = accept_snapshot(rows, 'north')
rows['A'][1] = 15
rows.pop('B')
rows['D'] = ['north', 10]
rows['C'][0] = 'north'
assert dict(accepted)['A'] == 5
assert dict(accepted)['B'] == 7
assert 'D' not in dict(accepted)
assert 'C' not in dict(accepted)
assert accept_snapshot(rows, 'north') == (('A', 15), ('C', 9), ('D', 10))
print('5 export snapshot checks passed')
```

In a sandbox, hold the job before the worker reads rows, make the four source changes, then release it. Compare record IDs and values in the finished file against the submission-time record and a fresh post-change export. If the product has no way to control worker timing, do not report this race check as conclusive.
