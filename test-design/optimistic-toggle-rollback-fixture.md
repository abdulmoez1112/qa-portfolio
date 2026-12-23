# UI QA: roll back a failed optimistic toggle

This offline fixture models a product's Save toggle. It uses synthetic outcomes with no network or product account. Confirm the target product's rules before comparing its UI.

## Expected behavior

The icon updates when clicked, before the server replies. Only one change can be pending. If saving fails, restore the last confirmed value and show an error. A retry starts from that restored value. A successful response makes the optimistic value the new confirmed value.

| Starting state | Action and outcome | Expected visible state |
| --- | --- | --- |
| Unsaved | Click Save; request pending | Saved with pending indicator |
| Save pending | Click again before response | Still saved, one pending request |
| Save pending | Server rejects Save | Unsaved with error |
| Unsaved with error | Retry; server accepts | Saved, no error |
| Saved | Click Unsave; server rejects | Saved with error |

## Run the fixture

Save as `save_toggle.py` and run `python3 save_toggle.py`.

```python
class Toggle:
    def __init__(self):
        self.confirmed = self.shown = False
        self.pending = self.error = False

    def click(self):
        if self.pending:
            return False
        self.shown = not self.confirmed
        self.pending, self.error = True, False
        return True

    def resolve(self, ok):
        assert self.pending
        if ok:
            self.confirmed = self.shown
        else:
            self.shown = self.confirmed
        self.pending, self.error = False, not ok

    def state(self):
        return self.shown, self.pending, self.error


ui = Toggle()
assert (ui.click(), ui.state()) == (True, (True, True, False))
assert (ui.click(), ui.state()) == (False, (True, True, False))
ui.resolve(False)
assert ui.state() == (False, False, True)
assert (ui.click(), ui.state()) == (True, (True, True, False))
ui.resolve(True)
assert ui.state() == (True, False, False)
assert (ui.click(), ui.state()) == (True, (False, True, False))
ui.resolve(False)
assert ui.state() == (True, False, True)
print('7 toggle state checks passed')
```

On a test build, hold the update response until the second click. Record how many requests the UI starts, then fail the pending request. Check the icon, button label, error, and whether a retry is available. After a successful retry, reload to check persistence; the local fixture does not test reload.
