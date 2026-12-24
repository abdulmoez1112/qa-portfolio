# Partial-update QA: omitted, null and empty fields

Local practice fixture for an application profile API. No endpoint or real account was used. The example treats omitted fields as unchanged, `null` as clearing the optional nickname, and `""` as an explicit empty nickname. A `null` display name is rejected without changing any field. Confirm the target API's own rules rather than assuming all PATCH endpoints behave this way.

| Patch | Expected saved nickname | Expected display name |
| --- | --- | --- |
| `{"display_name":"Sam"}` | `"Scout"` | `"Sam"` |
| `{"nickname":null}` | Null | `"Alex"` |
| `{"nickname":""}` | Empty string | `"Alex"` |
| `{"nickname":"New","display_name":null}` | `"Scout"` (rejected) | `"Alex"` |

Each example starts from the same saved record.

## Run the fixture

Save as `patch_fields.py` and run `python3 patch_fields.py`.

```python
original = dict(display_name='Alex', nickname='Scout')


def patch(record, update):
    if 'display_name' in update and update['display_name'] is None:
        return False, record.copy()
    return True, {**record, **update}


assert patch(original, {'display_name': 'Sam'}) == (True, dict(display_name='Sam', nickname='Scout'))
assert patch(original, {'nickname': None}) == (True, dict(display_name='Alex', nickname=None))
assert patch(original, {'nickname': ''}) == (True, dict(display_name='Alex', nickname=''))
assert patch(original, dict(nickname='New', display_name=None)) == (False, original)
assert original == dict(display_name='Alex', nickname='Scout')
print('5 partial-update fixture checks passed')
```

In a test environment, read the record again after each update, including after rejection. A pleasant response payload is not proof that the saved fields are correct. Compare JSON types and key presence, not just the UI label for a blank value.
