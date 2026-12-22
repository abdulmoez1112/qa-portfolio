# Search QA: counts for multi-select facets

A local reference fixture for a product list. IDs and attributes are synthetic; no live product was tested.

## Contract

Two colors selected together mean red OR blue. Filters from different groups combine with AND. For each color count, apply the selected size but ignore the color selection. This lets shoppers see how many items a different color would show. Zero stays visible in this example. Confirm the target product's facet policy before running a comparison.

| ID | Color | Size |
| --- | --- | --- |
| A | Red | Small |
| B | Red | Large |
| C | Blue | Small |
| D | Green | Small |
| E | Green | Large |

## Run the fixture

Save as `facets.py` and run `python3 facets.py`.

```python
items = [('A', 'red', 'S'), ('B', 'red', 'L'), ('C', 'blue', 'S'),
         ('D', 'green', 'S'), ('E', 'green', 'L')]
colors = ('red', 'blue', 'green')


def filter_items(size, selected):
    sized = [(key, color) for key, color, item_size in items if size == item_size]
    shown = [key for key, color in sized if not selected or color in selected]
    counts = {color: sum(c == color for _, c in sized) for color in colors}
    return shown, counts


assert filter_items('S', {'red', 'blue'}) == (['A', 'C'], dict(red=1, blue=1, green=1))
assert filter_items('S', {'blue'}) == (['C'], dict(red=1, blue=1, green=1))
assert filter_items('L', {'blue'}) == ([], dict(red=1, blue=0, green=1))
assert filter_items('L', set()) == (['B', 'E'], dict(red=1, blue=0, green=1))
print('4 result-and-count checks passed')
```

For a product test, capture item IDs and facet counts together after each change. After switching from Small to Large with Blue selected, check that clearing only Blue restores B and E while retaining the Large filter.
