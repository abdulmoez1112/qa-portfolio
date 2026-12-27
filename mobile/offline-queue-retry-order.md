# Mobile QA: replay a queued action once after reconnect

Local reference fixture for offline queuing. It uses synthetic actions and no network calls. The example contract allows one queued action per record. Reconnect replays it once, and a server rejection is shown to the user rather than retried silently.

| Step | Event | Expected queue | Expected visible state |
| --- | --- | --- | --- |
| 1 | Offline, mark note 1 done | One pending action | Saved offline |
| 2 | Offline, mark note 1 done again | Still one action | Saved offline |
| 3 | Reconnect, server accepts | Empty | Done |
| 4 | Offline, mark note 2 done; reconnect; server rejects | Empty | Error with retry |
| 5 | Retry after rejection, server accepts | Empty | Done |

## Run the fixture

Save as `offline_queue.py` and run `python3 offline_queue.py`.

```python
class Queue:
    def __init__(self):
        self.pending = {}
        self.shown = {}

    def queue(self, record):
        if record in self.pending:
            return False
        self.pending[record] = 'done'
        self.shown[record] = 'saved offline'
        return True

    def flush(self, accept):
        records = sorted(self.pending)
        self.pending.clear()
        for record in records:
            if accept:
                self.shown[record] = 'done'
            else:
                self.shown[record] = 'error'
        return records

    def retry(self, record):
        if self.shown.get(record) != 'error':
            return False
        self.shown[record] = 'done'
        return True


q = Queue()
assert q.queue('note-1') and not q.queue('note-1')
assert q.pending == {'note-1': 'done'} and q.shown['note-1'] == 'saved offline'
assert q.flush(True) == ['note-1'] and q.shown['note-1'] == 'done'
assert q.queue('note-2') and q.flush(False) == ['note-2']
assert q.pending == {} and q.shown['note-2'] == 'error'
assert q.retry('note-2') and q.shown['note-2'] == 'done'
assert not q.retry('note-2')
print('9 offline queue checks passed')
```

On a device, enable airplane mode, perform the action twice, then reconnect and confirm the server received one change. For the rejection path, use a sandbox record the server will refuse. Record whether the app also shows a stale pending indicator after the queue clears; this fixture does not model that.
