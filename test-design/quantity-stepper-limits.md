# Quantity stepper: check a changing stock limit

Runnable reference fixture for cart quantities. It uses synthetic inventory and no live cart. The sample policy keeps an existing quantity visible if stock falls below it. The shopper can reduce it or explicitly remove the line. Checkout stays disabled until the quantity is valid.

| Starting point | Action | Expected |
| --- | --- | --- |
| Quantity 1, stock 3 | Decrease | Keep 1; decrease is disabled |
| Quantity 2, stock 3 | Increase | Quantity 3; increase becomes disabled |
| Quantity 3, stock falls to 1 | Render current line | Show 3 and block checkout; do not silently alter it |
| Quantity 3, stock 1 | Decrease twice | Quantity 1; checkout is enabled |
| Quantity 1, stock falls to 0 | Render current line | Show 1 and block checkout; explicit removal remains available |

## Run the fixture

Save the block as `quantity.py` and run `python3 quantity.py`.

```python
def view(qty, stock):
    return qty, qty > 1, qty < stock, 1 <= qty <= stock


def step(qty, stock, change):
    if change == 1 and qty < stock:
        return qty + 1
    if change == -1 and qty > 1:
        return qty - 1
    return qty


assert step(1, 3, -1) == 1
assert view(step(2, 3, 1), 3) == (3, True, False, True)
assert view(3, 1) == (3, True, False, False)
assert step(3, 1, 1) == 3
assert view(step(step(3, 1, -1), 1, -1), 1) == (1, False, False, True)
assert view(1, 0) == (1, False, False, False)
print('6 quantity control checks passed')
```

The view tuple is `(quantity, can_decrease, can_increase, can_checkout)`. Explicit removal is a manual follow-up, outside the fixture. In a staging run, use an inventory control to change stock between reads. Record the quantity, control state and warning before accepting any proposed adjustment. Confirm the product's policy before treating a different behavior as a bug.
