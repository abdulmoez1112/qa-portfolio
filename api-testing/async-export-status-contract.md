# Async export QA: when should a download be available?

Local contract fixture for an export job. It tests synthetic status payloads, not a real endpoint or a downloaded file.

## Example contract

| Status | Download link | Error reason |
| --- | --- | --- |
| Queued | Absent | Absent |
| Running | Absent | Absent |
| Ready | Nonempty | Absent |
| Failed | Absent | Nonempty |

The export ID stays fixed while reading status. A ready state with an empty link is invalid. An old link on a failed job is also invalid.

## Run the fixture

Save as `export_status.py` and run `python3 export_status.py`.

```python
def valid(job_id, status, fields):
    if fields.get('id') != job_id:
        return False
    if status in ('queued', 'running'):
        return 'download' not in fields and 'reason' not in fields
    if status == 'ready':
        return bool(fields.get('download')) and 'reason' not in fields
    if status == 'failed':
        return bool(fields.get('reason')) and 'download' not in fields
    return False


cases = [
    ('queued', {'id': 'E1'}, True),
    ('running', {'id': 'E1'}, True),
    ('ready', {'id': 'E1', 'download': '/test-export.csv'}, True),
    ('failed', {'id': 'E1', 'reason': 'source unavailable'}, True),
    ('ready', {'id': 'E1', 'download': ''}, False),
    ('failed', {'id': 'E1', 'reason': 'failed', 'download': '/old.csv'}, False),
    ('ready', {'id': 'E2', 'download': '/test-export.csv'}, False),
]
for status, fields, expected in cases:
    assert valid('E1', status, fields) == expected, (status, fields)
print('7 export status checks passed')
```

A product follow-up should verify file contents after Ready, and verify that Failed lets the user start a fresh job. Use a sandbox, bounded checks, and product-defined status timing. This fixture does not test transitions or download expiry.
