# Local date filter: midnight boundaries

Use this fixture to verify an order-history or activity filter that accepts a calendar date. It runs offline with synthetic timestamps. It does not report results from a live app.

## Contract

A filter for December 17, 2026 in Asia/Karachi includes all events from the start of that local day up to, but not including, the start of December 18. The equivalent interval is `[2026-12-16T19:00:00Z, 2026-12-17T19:00:00Z)`. Filter by the declared display timezone, not the server's date or the timestamp's text prefix.

| UTC timestamp | Matches? | Purpose |
| --- | --- | --- |
| Dec 16, 18:59:59.999999 | No | Just before start |
| Dec 16, 19:00:00 | Yes | Exact start is inclusive |
| Dec 17, 00:00:00 | Yes | UTC midnight lies inside the selected day |
| Dec 17, 18:59:59.999999 | Yes | Fractional second just before end |
| Dec 17, 19:00:00 | No | Exact next midnight is exclusive |

## Run the reference check

Save the block as `date_filter.py` and run `python3 date_filter.py` with IANA timezone data installed. The fixture uses an end-to-end local-date comparison as a second check against the UTC range.

```python
from datetime import date, datetime, time, timedelta, timezone
from zoneinfo import ZoneInfo

zone = ZoneInfo('Asia/Karachi')
day = date(2026, 12, 17)
start = datetime.combine(day, time.min, zone).astimezone(timezone.utc)
end = datetime.combine(day + timedelta(days=1), time.min, zone).astimezone(timezone.utc)
cases = [
    ('2026-12-16T18:59:59.999999+00:00', False),
    ('2026-12-16T19:00:00+00:00', True),
    ('2026-12-17T00:00:00+00:00', True),
    ('2026-12-17T18:59:59.999999+00:00', True),
    ('2026-12-17T19:00:00+00:00', False),
]
for text, expected in cases:
    instant = datetime.fromisoformat(text)
    assert (start <= instant < end) == expected, text
    assert (instant.astimezone(zone).date() == day) == expected, text
print(f'{len(cases)} date boundary checks passed')
```

In a product test, seed a unique event for each timestamp. Verify the result list, item count and any export agree. Use an environment with the stated precision, or place the nearest test event one supported time unit before the boundary.
