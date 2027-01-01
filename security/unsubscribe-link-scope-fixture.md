# Unsubscribe link: one click, one category, one user

Runnable local fixture for a one-click unsubscribe link sent in email. No mail service was used; addresses and preferences are synthetic. The assumed contract: the link carries a token bound to one user and one category, it works without signing in, it changes only that category, pressing it again succeeds without changing anything, it cannot switch off transactional mail such as order receipts or security alerts, it expires after 90 days, and a token cannot be altered to reach another user.

| Case | Token | Expected |
| --- | --- | --- |
| Valid link | `user-a` / marketing, day 10 | Marketing off for user A, other categories unchanged |
| Second click | Same link, next day | Success, still off, nothing else changes |
| Neighbouring category | `user-a` / product updates | Marketing and security alerts stay on |
| Transactional category | `user-a` / security alerts | Refused, preference unchanged |
| Expired link | Day 101 for a 90-day token | Refused, preference unchanged |
| Another user | `user-b` / marketing | User B's preferences untouched |
| Tampered token | `user-a` link edited to `user-b` | Invalid token, both users unchanged |

## Run the fixture

Save the block as `unsubscribe_scope.py` and run `python3 unsubscribe_scope.py`.

```python
import hashlib

SECRET = 'fixture-secret'
TTL_DAYS = 90
TRANSACTIONAL = {'order receipts', 'security alerts'}


def make_token(user, category, issued_day):
    raw = f'{user}|{category}|{issued_day}'
    return raw + '|' + hashlib.sha256((raw + SECRET).encode()).hexdigest()[:16]


def redeem(prefs, token, today):
    parts = token.split('|')
    if len(parts) != 4:
        return 'invalid token', prefs
    user, category, issued_day, sig = parts
    raw = f'{user}|{category}|{issued_day}'
    if hashlib.sha256((raw + SECRET).encode()).hexdigest()[:16] != sig:
        return 'invalid token', prefs
    if today - int(issued_day) > TTL_DAYS:
        return 'expired token', prefs
    if category in TRANSACTIONAL:
        return 'category cannot be unsubscribed', prefs
    prefs = {u: dict(c) for u, c in prefs.items()}
    prefs[user][category] = False
    return 'unsubscribed', prefs


def fresh():
    return {
        'user-a': {'marketing': True, 'product updates': True, 'security alerts': True},
        'user-b': {'marketing': True, 'product updates': True, 'security alerts': True},
    }


cases = []

prefs = fresh()
msg, prefs = redeem(prefs, make_token('user-a', 'marketing', 10), 20)
cases.append(('valid token unsubscribes its category',
              msg == 'unsubscribed' and prefs['user-a']['marketing'] is False
              and prefs['user-a']['product updates'] is True))

msg, prefs = redeem(prefs, make_token('user-a', 'marketing', 10), 21)
cases.append(('repeat click idempotent',
              msg == 'unsubscribed' and prefs['user-a']['marketing'] is False))

prefs = fresh()
msg, prefs = redeem(prefs, make_token('user-a', 'product updates', 10), 20)
cases.append(('other categories unchanged',
              prefs['user-a']['marketing'] is True and prefs['user-a']['security alerts'] is True))

msg, prefs = redeem(prefs, make_token('user-a', 'security alerts', 10), 20)
cases.append(('transactional category refused',
              msg == 'category cannot be unsubscribed' and prefs['user-a']['security alerts'] is True))

msg, prefs = redeem(prefs, make_token('user-a', 'marketing', 10), 101)
cases.append(('expired token rejected',
              msg == 'expired token' and prefs['user-a']['marketing'] is True))

msg, prefs = redeem(prefs, make_token('user-a', 'marketing', 10), 20)
cases.append(('token only touches its own user', prefs['user-b']['marketing'] is True))

msg, prefs = redeem(prefs, make_token('user-a', 'marketing', 10).replace('user-a', 'user-b', 1), 20)
cases.append(('tampered token rejected', msg == 'invalid token' and prefs['user-b']['marketing'] is True))

failed = [name for name, ok in cases if not ok]
assert not failed, failed
print(f'{len(cases)} unsubscribe scope checks passed')
```

The fixture checks the decision, not the delivery: it does not prove that the next campaign skips the address. For a real run, unsubscribe through the link, then send a test campaign to that address and confirm the record in the suppression list, and check that the confirmation page names the category rather than a generic "you have been unsubscribed". Link scanners that pre-fetch URLs are a known false-positive source and need their own test.
