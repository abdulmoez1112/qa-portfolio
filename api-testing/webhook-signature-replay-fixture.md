# Webhook receiver: signature, replay window and out-of-order events

Runnable local fixture for an incoming webhook endpoint. No network was used; the sender and secret are local to the fixture. The assumed contract: each request carries an HMAC-SHA256 signature over the timestamp and the raw body with a shared secret; a request whose timestamp is more than 300 seconds old is refused; a repeated event id is acknowledged with 200 but processed only once; and an event that arrives after a newer one has been processed does not overwrite the newer state.

| Case | Request | Expected |
| --- | --- | --- |
| Valid signature | Fresh timestamp, matching HMAC | 200, event processed |
| Tampered body | Signature from a different body | 401 bad signature |
| Wrong secret | Well-formed but incorrect HMAC | 401 bad signature |
| Stale timestamp | 301 seconds old | 401 stale timestamp |
| At the tolerance edge | Exactly 300 seconds old | 200, processed |
| Duplicate delivery | Same event id sent again | 200 duplicate ignored, processed once |
| No signature header | Header missing | 401 missing signature |
| Out-of-order event | Older event arrives after a newer one | 200, newer state kept |

## Run the fixture

Save the block as `webhook_signature.py` and run `python3 webhook_signature.py`.

```python
import hashlib
import hmac

SECRET = b'fixture-shared-secret'
TOLERANCE_SECONDS = 300


def sign(body, timestamp):
    mac = hmac.new(SECRET, f'{timestamp}.'.encode() + body, hashlib.sha256).hexdigest()
    return f't={timestamp},v1={mac}'


def receive(store, headers, body, now):
    header = headers.get('signature')
    if not header:
        return 401, 'missing signature'
    try:
        parts = dict(p.split('=', 1) for p in header.split(','))
        timestamp = int(parts['t'])
        signature = parts['v1']
    except (KeyError, ValueError):
        return 401, 'malformed signature'
    expected = hmac.new(SECRET, f'{timestamp}.'.encode() + body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, signature):
        return 401, 'bad signature'
    if now - timestamp > TOLERANCE_SECONDS:
        return 401, 'stale timestamp'
    event_id = body.split(b'"id":"')[1].split(b'"')[0].decode()
    if event_id in store['processed']:
        return 200, 'duplicate ignored'
    store['processed'].add(event_id)
    at = int(body.split(b'"at":')[1].split(b',')[0])
    current = store['state']
    current_at = int(current.split(b'"at":')[1].split(b',')[0]) if current else -1
    if at >= current_at:
        store['state'] = body
    return 200, 'processed'


def event(event_id, at, amount):
    return f'{{"id":"{event_id}","at":{at},"amount":{amount}}}'.encode()


cases = []
store = {'processed': set(), 'state': None}

body = event('evt-1', 100, 50)
status, note = receive(store, {'signature': sign(body, 1000)}, body, 1000)
cases.append(('valid signature accepted', status == 200 and note == 'processed'))

tampered = event('evt-2', 101, 500)
status, note = receive(store, {'signature': sign(body, 1000)}, tampered, 1000)
cases.append(('tampered body rejected', status == 401 and note == 'bad signature'))

wrong = 't=1000,v1=' + '0' * 64
status, note = receive(store, {'signature': wrong}, body, 1000)
cases.append(('wrong signature rejected', status == 401 and note == 'bad signature'))

body3 = event('evt-3', 102, 60)
status, note = receive(store, {'signature': sign(body3, 1000)}, body3, 1301)
cases.append(('stale timestamp rejected', status == 401 and note == 'stale timestamp'))

status, note = receive(store, {'signature': sign(body3, 1000)}, body3, 1300)
cases.append(('exactly at tolerance accepted', status == 200 and note == 'processed'))

status, note = receive(store, {'signature': sign(body3, 1000)}, body3, 1001)
cases.append(('duplicate event processed once', status == 200 and note == 'duplicate ignored'
              and len(store['processed']) == 2))

status, note = receive(store, {}, body3, 1000)
cases.append(('missing signature rejected', status == 401 and note == 'missing signature'))

newer = event('evt-9', 200, 99)
receive(store, {'signature': sign(newer, 1000)}, newer, 1000)
older = event('evt-8', 150, 10)
receive(store, {'signature': sign(older, 1000)}, older, 1000)
cases.append(('older event after newer is ignored by handler rule', store['state'] == newer))

failed = [name for name, ok in cases if not ok]
assert not failed, failed
print(f'{len(cases)} webhook signature checks passed')
```

The fixture checks the receiver's decisions on synthetic payloads. A live check needs the sender's real secret and a replayed delivery, plus confirmation that the duplicate is not just acknowledged but has no second side effect, such as a second fulfilment or a second email. Clock skew between sender and receiver is the usual reason a correct signature is refused, so the tolerance and the servers' time source belong in the test notes.
