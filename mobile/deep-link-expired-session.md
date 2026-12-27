# Mobile QA: a deep link opened with an expired session

Runnable local fixture for app launch from a link. It uses synthetic navigation state, not a real device or app. The example contract resumes the exact target after sign-in. A link to a record the user cannot access shows a not-found state instead of the home screen.

| Launch state | Link target | Expected after resolving | Expected after sign-in |
| --- | --- | --- | --- |
| Signed in | Accessible record | Record screen | Not applicable |
| Signed out | Accessible record | Sign-in screen | Record screen, once |
| Expired session | Accessible record | Sign-in screen | Record screen, once |
| Signed in | Missing record | Not-found screen | Not applicable |
| Signed out | Missing record | Sign-in screen | Not-found screen |
| Expired session | Missing record | Sign-in screen | Not-found screen |

## Run the fixture

Save as `deep_link.py` and run `python3 deep_link.py`.

```python
routes = {'/order/7': 'order-7', '/order/9': None}


def launch(session, path):
    target = routes.get(path, 'missing')
    if session in ('signed_out', 'expired'):
        return 'sign_in', target
    return ('not_found' if target is None else target), None


def after_sign_in(pending):
    return 'not_found' if pending is None else pending


assert launch('signed_in', '/order/7') == ('order-7', None)
assert launch('signed_out', '/order/7') == ('sign_in', 'order-7')
assert launch('expired', '/order/7') == ('sign_in', 'order-7')
assert launch('signed_in', '/order/9') == ('not_found', None)
assert after_sign_in(launch('signed_out', '/order/9')[1]) == 'not_found'
assert after_sign_in(launch('expired', '/order/7')[1]) == 'order-7'
print('6 deep link launch checks passed')
```

On a device, force-quit the app between launches. Test a cold start and a backgrounded app separately, and confirm the target appears once rather than after a second navigation. Do not report a stored redirect as working until a cold start with an expired session reaches the record.
