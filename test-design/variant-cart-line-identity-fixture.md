# Cart QA: merge identical variants, not identical titles

A local reference fixture for checking how a cart groups variants. It uses synthetic variant IDs and does not send any cart requests.

## Contract

Both variants are displayed as `Desk Lamp`. Adding the same immutable variant ID twice increments its quantity. Adding a different variant makes a separate line, even if the shared title is identical. Removing a variant changes only its own line.

| Action | Expected quantities | Expected subtotal in cents |
| --- | --- | ---: |
| Add matte small | Matte small 1 | 1200 |
| Add matte small again | Matte small 2 | 2400 |
| Add matte large | Matte small 2, matte large 1 | 3900 |
| Remove matte small line | Matte large 1 | 1500 |

## Run the fixture

Save as `cart_lines.py` and run `python3 cart_lines.py`.

```python
from collections import Counter

unit_price = {'matte-s': 1200, 'matte-l': 1500}
cart = Counter()
steps = [
    ('add', 'matte-s', {'matte-s': 1}, 1200),
    ('add', 'matte-s', {'matte-s': 2}, 2400),
    ('add', 'matte-l', {'matte-s': 2, 'matte-l': 1}, 3900),
    ('remove-line', 'matte-s', {'matte-l': 1}, 1500),
]
for action, variant, expected_lines, expected_total in steps:
    if action == 'add':
        cart[variant] += 1
    else:
        del cart[variant]
    actual_total = sum(unit_price[key] * qty for key, qty in cart.items())
    assert dict(cart) == expected_lines, (action, variant, cart)
    assert actual_total == expected_total, (action, variant, actual_total)
print('8 cart line and subtotal checks passed')
```

On a test storefront, record the displayed variant options and quantity for each line after every step. Reopen the cart after removing the first line and confirm the remaining variant and amount. Ignore order of lines unless it is part of the product contract.
