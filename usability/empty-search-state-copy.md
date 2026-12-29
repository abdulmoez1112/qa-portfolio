# Empty states: three different "no results" cases

Local reference fixture for an empty search result screen. It uses synthetic cases, not a live page. The example contract requires a different message for each cause, and a way out of each one. Confirm the product's copy before treating a wording difference as a defect.

| Case | Cause | Expected message intent | Expected action offered |
| --- | --- | --- | --- |
| Query matches nothing | No data matches | Say the search term found nothing | Clear the search |
| Query matches, filters remove all | Filters too narrow | Name the filter as the cause | Reset filters, keep the search |
| No records exist at all | Empty account | Explain nothing has been added yet | Create the first record |

## Run the fixture

Save as `empty_states.py` and run `python3 empty_states.py`.

```python
def state(query, matches, filters_active, total_records):
    if total_records == 0:
        return 'no_records', 'create'
    if matches == 0 and filters_active:
        return 'filters_removed_all', 'reset_filters'
    if matches == 0:
        return 'no_match', 'clear_search'
    return 'results', None


assert state('', 0, False, 0) == ('no_records', 'create')
assert state('lamp', 0, False, 12) == ('no_match', 'clear_search')
assert state('lamp', 0, True, 12) == ('filters_removed_all', 'reset_filters')
assert state('lamp', 4, True, 12) == ('results', None)
print('4 empty state checks passed')
```

A copy review follows the fixture: read the three messages out of context and check that each names its own cause. On a test account, reach all three states and confirm each offered action actually resolves it, since a working-looking button that returns the same empty screen is the usual failure here.
