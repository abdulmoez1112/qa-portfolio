# Import QA: duplicate IDs after trimming

A local reference fixture for a bulk import preview. This uses synthetic data, does not connect to a product, and does not apply any imports.

## Contract

Trim surrounding spaces before comparing IDs, but preserve leading zeroes. Match normalized IDs against both existing records and earlier rows in this file. For this example, reject the later occurrence within the file, and show one reason per rejected row. The preview does not change stored data.

| Line | Supplied ID | Expected preview |
| ---: | --- | --- |
| 2 | ` 0017 ` | Existing record `0017`; reject |
| 3 | `17` | New ID; accept |
| 4 | ` 17 ` | Duplicate in file after trimming; reject |
| 5 | Three spaces | Missing ID after trimming; reject |
| 6 | `0018` | New ID; accept |

Line 1 is the header. The expected summary is 2 accepted and 3 rejected, with no writes during preview.

## Run the fixture

Save as `preview.py` and run `python3 preview.py`.

```python
existing = {'0017'}
source = [' 0017 ', '17', ' 17 ', '   ', '0018']


def preview(stored, incoming):
    accepted = set()
    outcomes = []
    for line, raw_id in enumerate(incoming, 2):
        key = raw_id.strip()
        if not key:
            state = 'missing'
        elif key in stored:
            state = 'existing'
        elif key in accepted:
            state = 'duplicate'
        else:
            state = 'accepted'
            accepted.add(key)
        outcomes.append((line, key, state))
    return outcomes


actual = preview(existing, source)
assert actual == [(2, '0017', 'existing'), (3, '17', 'accepted'),
                  (4, '17', 'duplicate'), (5, '', 'missing'),
                  (6, '0018', 'accepted')]
assert sum(state == 'accepted' for _, _, state in actual) == 2
assert sum(state != 'accepted' for _, _, state in actual) == 3
assert existing == {'0017'}
print('4 import preview checks passed')
```

In a product test, compare row numbers and reasons as well as counts. Reload the destination list before committing anything to verify the preview had no side effects. Test case-folding or update-on-match only when the product's rules specify them.
