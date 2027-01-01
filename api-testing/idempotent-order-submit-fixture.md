# Order submit: a retry must not create a second order

Runnable local fixture for an order endpoint that takes an `Idempotency-Key` header. No payment provider, database or browser was used; every order is synthetic. The assumed contract: the key is required, the server keeps the first response for 24 hours, a repeat with the same key and the same body returns that original order, a repeat with the same key but a different body is refused instead of silently returning the first order, a second request arriving while the first is still in flight is refused as in progress, and a key used again after it expires starts a new order.

| Case | Sent | Expected |
| --- | --- | --- |
| First submit | Key `k-1`, amount 50 | 201, order 1 stored |
| Retry | Key `k-1`, amount 50 | 200, order 1 returned, still one order |
| Key reused with a new amount | Key `k-1`, amount 500 | 409 refused, still one order |
| New purchase | Key `k-2`, amount 50 | 201, order 2 stored |
| No key | No header | 400 refused, no order |
| Duplicate while in flight | Key `k-3` sent twice at once | 409 in progress, no second order |
| Replay after the 24-hour window | Key `k-1`, amount 50, day 2 | 201, a new order is created |

## Run the fixture

Save the block as `idempotent_submit.py` and run `python3 idempotent_submit.py`.

```python
KEY_TTL_HOURS = 24


class OrderAPI:
    """Assumed contract: every submit carries an Idempotency-Key header."""

    def __init__(self):
        self.orders = []
        self.keys = {}      # key -> {'order': id, 'body': hash, 'created_at': hours}
        self.in_flight = set()

    def submit(self, key, body, now_hours):
        if key is None:
            return 400, 'missing key'
        if key in self.in_flight:
            return 409, 'in progress'
        record = self.keys.get(key)
        if record and now_hours - record['created_at'] <= KEY_TTL_HOURS:
            if record['body'] != body:
                return 409, 'key reused with different body'
            return 200, record['order']
        self.in_flight.add(key)
        order_id = len(self.orders) + 1
        self.orders.append({'id': order_id, 'body': body})
        self.keys[key] = {'order': order_id, 'body': body, 'created_at': now_hours}
        self.in_flight.discard(key)
        return 201, order_id


def body(amount):
    return {'amount': amount, 'currency': 'USD'}


cases = []

api = OrderAPI()
status, order = api.submit('k-1', body(50), 0)
cases.append(('first submit creates order', status == 201 and order == 1 and len(api.orders) == 1))

status, order = api.submit('k-1', body(50), 0.1)
cases.append(('same key returns same order', status == 200 and order == 1 and len(api.orders) == 1))

status, order = api.submit('k-1', body(500), 0.2)
cases.append(('same key different body rejected', status == 409 and len(api.orders) == 1))

status, order = api.submit('k-2', body(50), 0.3)
cases.append(('new key creates second order', status == 201 and order == 2 and len(api.orders) == 2))

status, order = api.submit(None, body(50), 0.4)
cases.append(('missing key rejected', status == 400 and len(api.orders) == 2))

api.in_flight.add('k-3')
status, order = api.submit('k-3', body(70), 0.5)
api.in_flight.discard('k-3')
cases.append(('concurrent duplicate rejected', status == 409 and len(api.orders) == 2))

status, order = api.submit('k-1', body(50), 25)
cases.append(('replay after 24h expiry creates order', status == 201 and len(api.orders) == 3))

failed = [name for name, ok in cases if not ok]
assert not failed, failed
print(f'{len(cases)} idempotent submit checks passed')
```

The fixture models the server's answer only. A real check also needs the payment side: the same key retried after a network timeout must not produce a second charge, and the order count must be read from the store rather than from the response. Card declines, partial captures and refunds are out of scope.
