# Upload batch: validate before anything is stored

Runnable local fixture for a multi-file upload endpoint. No server, storage bucket or browser was used; every file is synthetic. The assumed contract: a batch accepts PNG, JPG and PDF only, each file up to 5 MB, at most 10 files per batch, and validation runs over the whole batch before anything is written. If any file fails, the batch stores nothing and the response names each rejected file by its position and reason. A retry re-sends only the file that failed.

| Case | Sent | Expected |
| --- | --- | --- |
| Valid batch | `a.png` 10 B, `b.pdf` 20 B | Both stored |
| Size boundary | `limit.png` exactly 5 MB | Stored |
| Size boundary | `big.png` 5 MB + 1 B | Reject: too large |
| Type allowlist | `setup.exe` | Reject: type not allowed |
| Extension case | `SHOT.PNG` | Stored |
| Empty file | `empty.png` 0 B | Reject: empty file |
| Batch limit | 11 PNG files | Reject: too many files, nothing stored |
| Partial failure | `ok.png`, `bad.txt`, `ok2.pdf` | Whole batch rejected, error names `bad.txt` at index 1 |
| Retry | The two valid files plus `fixed.pdf` | All three stored, no duplicates |
| Filename safety | `../evil.png` | Reject: invalid filename |

## Run the fixture

Save the block as `upload_batch.py` and run `python3 upload_batch.py`.

```python
ALLOWED = {'.png', '.jpg', '.pdf'}
MAX_BYTES = 5 * 1024 * 1024
MAX_FILES = 10


def validate(files):
    """Return (stored, errors). A batch is rejected as a whole if any file fails."""
    errors = []
    if len(files) > MAX_FILES:
        return [], [{'name': None, 'reason': 'too many files'}]
    for index, f in enumerate(files):
        name = f['name']
        ext = name[name.rfind('.'):].lower() if '.' in name else ''
        if '..' in name or '/' in name or '\\' in name:
            errors.append({'name': name, 'index': index, 'reason': 'invalid filename'})
        elif ext not in ALLOWED:
            errors.append({'name': name, 'index': index, 'reason': 'type not allowed'})
        elif f['size'] == 0:
            errors.append({'name': name, 'index': index, 'reason': 'empty file'})
        elif f['size'] > MAX_BYTES:
            errors.append({'name': name, 'index': index, 'reason': 'too large'})
    if errors:
        return [], errors
    return [f['name'] for f in files], []


def size(n):
    return {'name': n[0], 'size': n[1]}


cases = []
# 1 valid batch
stored, errors = validate([size(('a.png', 10)), size(('b.pdf', 20))])
cases.append(('valid batch stored', stored == ['a.png', 'b.pdf'] and errors == []))
# 2 exact limit accepted, one byte over rejected
stored, errors = validate([size(('limit.png', MAX_BYTES))])
cases.append(('exact size limit accepted', stored == ['limit.png'] and errors == []))
stored, errors = validate([size(('big.png', MAX_BYTES + 1))])
cases.append(('one byte over rejected', stored == [] and errors[0]['reason'] == 'too large'))
# 3 disallowed type
stored, errors = validate([size(('setup.exe', 10))])
cases.append(('exe rejected', stored == [] and errors[0]['reason'] == 'type not allowed'))
# 4 uppercase extension accepted
stored, errors = validate([size(('SHOT.PNG', 10))])
cases.append(('uppercase extension accepted', stored == ['SHOT.PNG']))
# 5 empty file rejected
stored, errors = validate([size(('empty.png', 0))])
cases.append(('empty file rejected', stored == [] and errors[0]['reason'] == 'empty file'))
# 6 too many files, nothing stored
stored, errors = validate([size((f'f{i}.png', 5)) for i in range(11)])
cases.append(('11 files rejected', stored == [] and errors[0]['reason'] == 'too many files'))
# 7 one bad file rejects the whole batch and names it
stored, errors = validate([size(('ok.png', 10)), size(('bad.txt', 10)), size(('ok2.pdf', 10))])
cases.append(('partial batch rejected whole', stored == [] and len(errors) == 1
              and errors[0]['name'] == 'bad.txt' and errors[0]['index'] == 1))
# 8 retry only the failed file, no duplicates
stored, errors = validate([size(('ok.png', 10)), size(('ok2.pdf', 10)), size(('fixed.pdf', 10))])
cases.append(('retry adds failed file only', stored == ['ok.png', 'ok2.pdf', 'fixed.pdf'] and errors == []))
# 9 traversal filename rejected
stored, errors = validate([size(('../evil.png', 10))])
cases.append(('traversal rejected', stored == [] and errors[0]['reason'] == 'invalid filename'))

failed = [name for name, ok in cases if not ok]
assert not failed, failed
print(f'{len(cases)} upload batch checks passed')
```

For a real API, compare the response body with the stored objects, not only the status code: a batch that answers 200 while writing the valid files is the failure this fixture is written to catch. Progress display, resumable uploads, virus scanning and per-file concurrency are out of scope here.
