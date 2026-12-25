# Checkout QA: offer start and end boundaries

This offline fixture models a scheduled promotion. The promotion starts at 10:00 UTC and ends at 11:00 UTC. Start is inclusive and end is exclusive. The checkout review uses the current time and rechecks eligibility, rather than keeping an expired cart quote. No live promotion or checkout was tested.

| Time around the window | Expected eligibility |
| --- | --- |
| One second before 10:00 | No |
| Exactly 10:00 | Yes |
| One second before 11:00 | Yes |
| Exactly 11:00 | No |
| One second after 11:00 | No |

## Run the fixture

Save as `offer_window.py` and run `python3 offer_window.py`.

```python
from datetime import datetime, timedelta, timezone

start = datetime(2026, 12, 25, 10, tzinfo=timezone.utc)
end = start + timedelta(hours=1)
second = timedelta(seconds=1)


def eligible(now):
    return start <= now < end


cases = [(start-second, False), (start, True), (end-second, True),
         (end, False), (end+second, False)]
for now, expected in cases:
    assert eligible(now) == expected, now
assert eligible(end-second) and not eligible(end)  # Cart, then review.
assert eligible(datetime.fromisoformat('2026-12-25T15:00:00+05:00'))
print('7 scheduled offer checks passed')
```

For a staging run, use a controlled clock and one eligible cart. Move from cart to review across the end boundary. Compare both prices and verify that the user sees the changed total before placing an order. Switch display timezone as a separate check; it should not change which instant qualifies. Confirm whether the real store honors or expires an existing quote before applying this fixture.
