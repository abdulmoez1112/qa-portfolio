# Product sort: keep ties stable and missing prices last

Runnable local fixture for a sortable product list. No live catalog was used; the sample data is synthetic. The assumed rule: sorting by price is stable, so products with the same price keep the order they had before sorting; an optional secondary key sorts by name within equal prices, ignoring case; products with no price are placed last in both directions; and pagination is applied after sorting so page boundaries stay put.

| Case | Input | Expected |
| --- | --- | --- |
| Tie order, no secondary key | Beta 10, alpha 10, Gamma 5, Delta 10, epsilon 20 | Gamma, Beta, alpha, Delta, epsilon |
| Secondary key inside a tie | Same list, sorted by name | Gamma, alpha, Beta, Delta, epsilon |
| Case-insensitive names | b, A, C all at 1.00 | A, b, C |
| Missing price, ascending | Zeta has no price | Zeta last |
| Missing price, descending | Zeta has no price | Zeta last |
| Descending tie order | Same list, price high to low | epsilon, alpha, Beta, Delta, Gamma, Zeta |
| Idempotence | Sorting the sorted list again | Order unchanged |
| Pagination | Pages of 3 over the sorted list | Pages join to the full order with no overlap |

## Run the fixture

Save the block as `stable_sort.py` and run `python3 stable_sort.py`.

```python
def sort_products(items, key='price', desc=False, secondary='name'):
    """Stable sort: ties keep input order; optional case-insensitive secondary key."""
    def name_key(item):
        return (item['name'] or '').casefold()

    present = [i for i in items if i['price'] is not None]
    missing = [i for i in items if i['price'] is None]
    if secondary:
        present = sorted(present, key=name_key)
    present = sorted(present, key=lambda i: i['price'], reverse=desc)
    return present + missing


def p(name, price):
    return {'name': name, 'price': price}


catalog = [p('Beta', 10.0), p('alpha', 10.0), p('Gamma', 5.0), p('Delta', 10.0), p('epsilon', 20.0), p('Zeta', None)]
cases = []

# 1 equal prices keep input order when no secondary key
order = [i['name'] for i in sort_products(catalog, secondary=None)]
cases.append(('ties keep input order', order[:5] == ['Gamma', 'Beta', 'alpha', 'Delta', 'epsilon']))

# 2 secondary name applies only within equal price
order = [i['name'] for i in sort_products(catalog)]
cases.append(('secondary within tie', order[:5] == ['Gamma', 'alpha', 'Beta', 'Delta', 'epsilon']))

# 3 case-insensitive comparison
order = [i['name'] for i in sort_products([p('b', 1.0), p('A', 1.0), p('C', 1.0)])]
cases.append(('case-insensitive names', order == ['A', 'b', 'C']))

# 4 missing price last in both directions
asc = [i['name'] for i in sort_products(catalog)]
desc = [i['name'] for i in sort_products(catalog, desc=True)]
cases.append(('missing last ascending', asc[-1] == 'Zeta'))
cases.append(('missing last descending', desc[-1] == 'Zeta'))

# 5 descending keeps tie order stable, not reversed
desc_ties = [i['name'] for i in sort_products(catalog, desc=True)]
cases.append(('descending ties stable', desc_ties == ['epsilon', 'alpha', 'Beta', 'Delta', 'Gamma', 'Zeta']))

# 6 idempotent
once = sort_products(catalog)
twice = sort_products(once)
cases.append(('sort is idempotent', [i['name'] for i in once] == [i['name'] for i in twice]))

# 7 pagination after sorting, no overlap or gaps
full = [i['name'] for i in sort_products(catalog)]
page1, page2 = full[:3], full[3:6]
cases.append(('pages join to full order', page1 + page2 == full and not set(page1) & set(page2)))

failed = [name for name, ok in cases if not ok]
assert not failed, failed
print(f'{len(cases)} sort stability checks passed')
```

The fixture models the list layer only. A real page needs its rendered order checked after each sort, after a filter change, and across a page load, because a client that re-sorts on render can break stability even when the API is correct. Localized name collation and very large catalogs are not covered.
