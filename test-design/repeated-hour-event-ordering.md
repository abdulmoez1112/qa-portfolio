# Event history: ordering across a repeated clock hour

Practice fixture for a history screen with newest-first sorting. It checks a local reference model with synthetic events. No product, API or database was tested.

## Expected behavior

In `America/New_York` on November 1, 2026, the local clock repeats the 01:00 hour. An event displayed at 01:10 EST can be newer than an event at 01:50 EDT. Sort by the stored instant, never by the rendered wall time. When instant values tie, this fixture uses ascending immutable event ID so page boundaries stay stable.

| Event | UTC | Local display |
| --- | --- | --- |
| EVT-1 | 05:50 | 01:50 EDT |
| EVT-2 | 06:10 | 01:10 EST |
| EVT-3 | 06:10 | 01:10 EST |
| EVT-4 | 06:55 | 01:55 EST |

Expected order: `EVT-4`, `EVT-2`, `EVT-3`, `EVT-1`. At a page size of two, the timestamp tie spans pages intentionally. A timestamp-only cursor could omit or repeat a row; compare unique IDs as well as labels.

## Run the reference check

Save as `event_order.py` and run `python3 event_order.py` with IANA timezone data installed. The slicing below gives expected page contents; it does not implement or validate a product's pagination cursor.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

zone = ZoneInfo('America/New_York')
seed = [('EVT-3', '06:10'), ('EVT-1', '05:50'),
        ('EVT-4', '06:55'), ('EVT-2', '06:10')]
rows = [(key, datetime.fromisoformat(f'2026-11-01T{clock}:00+00:00'))
        for key, clock in seed]
labels = {key: instant.astimezone(zone).strftime('%H:%M %Z')
          for key, instant in rows}
assert labels == {'EVT-1': '01:50 EDT', 'EVT-2': '01:10 EST',
                  'EVT-3': '01:10 EST', 'EVT-4': '01:55 EST'}
ordered = [key for key, instant in sorted(
    rows, key=lambda row: (-row[1].timestamp(), row[0]))]
assert ordered == ['EVT-4', 'EVT-2', 'EVT-3', 'EVT-1']
assert ordered[:2] == ['EVT-4', 'EVT-2']
assert ordered[2:] == ['EVT-3', 'EVT-1']
assert len(set(ordered)) == len(seed)
print('5 history ordering and display checks passed')
```

For a manual run, keep the seed fixed, set the display timezone, and record the visible labels and IDs on each page. Reload, then repeat the same navigation and compare the ID order. Report label ambiguity separately from missing events or incorrect sort order.
