# Search QA: reset the page when a filter changes

A local reference fixture for filtered pagination. This model uses synthetic results, not a real search backend.

## Contract

Changing a filter resets to page 1 before slicing results. Page 1 is also the internal state of an empty list, although the UI can hide pagination. When the same filter is re-applied, the current valid page is kept. IDs are pre-sorted in this fixture to isolate page behavior.

| Prior page and filter | Action | Expected page | Expected IDs |
| --- | --- | ---: | --- |
| 3, All | Select Red | 1 | B, E |
| 3, All | Select Blue | 1 | A, C |
| 2, Blue | Re-apply Blue | 2 | F |
| 2, Blue | Select Green | 1 | None |
| 1, Green | Clear filter | 1 | A, B |

## Run the fixture

Save as `page_reset.py` and run `python3 page_reset.py`.

```python
results = {'all': list('ABCDEF'), 'red': list('BE'),
           'blue': list('ACF'), 'green': []}
page_size = 2


def apply_filter(page, old, new):
    ids = results[new]
    last = max(1, (len(ids) + page_size - 1) // page_size)
    page = 1 if old != new else min(page, last)
    start = (page - 1) * page_size
    return page, ids[start:start + page_size]


assert apply_filter(3, 'all', 'red') == (1, ['B', 'E'])
assert apply_filter(3, 'all', 'blue') == (1, ['A', 'C'])
assert apply_filter(2, 'blue', 'blue') == (2, ['F'])
assert apply_filter(2, 'blue', 'green') == (1, [])
assert apply_filter(1, 'green', 'all') == (1, ['A', 'B'])
print('5 filter/pagination transition checks passed')
```

In a browser run, compare the selected filter, footer state and rendered IDs. When the route includes a page number, verify reload also shows the intended page. The fixture does not cover browser history or out-of-order network responses.
