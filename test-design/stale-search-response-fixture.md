# Search QA: ignore responses for old queries

This offline fixture models what the search screen should display when requests complete out of order. It does not send requests to a real service.

## Expected behavior

Each request carries an increasing ID. Only the response for the active ID can replace the results or error state. Compare IDs, not query text: the same text can be submitted twice and return different results. Transport cancellation may save work, but it is not the correctness check in this fixture.

| Sequence after submitting A, then B | Expected screen |
| --- | --- |
| B succeeds, then A succeeds | Keep B's results |
| A fails while B is pending | Keep B's loading state |
| B fails, then A succeeds | Keep B's error |
| Both submissions have the same text; the newer one wins | Keep the newer response |

## Run the fixture

Save as `latest_search.py` and run `python3 latest_search.py`.

```python
class Search:
    def __init__(self):
        self.latest = 0
        self.screen = ('idle', None)

    def submit(self, query):
        self.latest += 1
        self.screen = ('loading', query)
        return self.latest

    def complete(self, request, status, data):
        if request == self.latest:
            self.screen = (status, data)


def run(queries, completions, expected):
    search = Search()
    requests = [search.submit(query) for query in queries]
    for which, status, data in completions:
        search.complete(requests[which], status, data)
    assert search.screen == expected, (queries, completions, search.screen)


run(('A', 'B'), [(1, 'success', ['B1']), (0, 'success', ['A1'])],
    ('success', ['B1']))
run(('A', 'B'), [(0, 'error', 'timeout')], ('loading', 'B'))
run(('A', 'B'), [(1, 'error', 'unavailable'), (0, 'success', ['A1'])],
    ('error', 'unavailable'))
run(('A', 'A'), [(1, 'success', ['new']), (0, 'success', ['old'])],
    ('success', ['new']))
print('4 search response ordering checks passed')
```

In a sandbox, delay responses independently, then record the query, spinner, error and result IDs after each response. Do not rely on a fixed wait to establish completion order.
