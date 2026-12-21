# Product options: show the combination price

A runnable local reference fixture for a product detail page. It uses synthetic variants, not a live store. Prices are in cents; tax and shipping are out of scope.

## Contract

A selection is the pair `(size, finish)`. Display the exact variant price, not the parent product's starting price. If the pair does not exist, show no price and disable Add to Cart. If it exists but is out of stock, keep its price visible and disable Add to Cart. Confirm these display rules before applying the fixture to a product.

| Size | Finish | Expected displayed cents | Can add? |
| --- | --- | ---: | --- |
| Small | Matte | 1200 | Yes |
| Small | Gloss | 1450 | No, out of stock |
| Large | Matte | 1500 | Yes |
| Large | Gloss | None | No, unavailable combination |

## Run the fixture

Save as `variant_price.py` and run `python3 variant_price.py`.

```python
variants = {
    ('Small', 'Matte'): (1200, 4),
    ('Small', 'Gloss'): (1450, 0),
    ('Large', 'Matte'): (1500, 2),
}


def display(size, finish):
    variant = variants.get((size, finish))
    if variant is None:
        return None, False
    price, stock = variant
    return price, stock > 0


sequence = [
    ('Small', 'Matte', (1200, True)),
    ('Small', 'Gloss', (1450, False)),
    ('Large', 'Gloss', (None, False)),
    ('Large', 'Matte', (1500, True)),
    ('Small', 'Matte', (1200, True)),
]
for size, finish, expected in sequence:
    assert display(size, finish) == expected, (size, finish)
print('5 option-price checks passed')
```

For the UI follow-up, change just one option at a time in the order above. Check the price and button after each change without refreshing. An unavailable combination must not retain the prior variant's price. The local model computes each state independently; UI state carryover must be tested separately.
