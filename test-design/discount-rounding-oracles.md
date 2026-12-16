# Checkout discount rounding: test oracles

Practice fixture for checking a percentage promotion. All prices are synthetic. This is an executable check of a reference model, not a test run against SauceDemo or a live checkout.

## Rule under test

Apply a 15% discount to the **eligible subtotal**, round the discount to the nearest cent (ties round up), then subtract it from the entire subtotal. Ineligible items add to the amount due but do not earn a discount. Shipping and tax are out of scope. Confirm the actual product rule before reusing the expected values.

| Case | Eligible cents | Ineligible cents | Discount | Amount due | What it catches |
| --- | ---: | ---: | ---: | ---: | --- |
| D01 | 9 | 0 | 1 | 8 | Below the rounding tie |
| D02 | 10 | 0 | 2 | 8 | Exact half-cent; round up |
| D03 | 11 | 0 | 2 | 9 | Above the rounding tie |
| D04 | 10 | 499 | 2 | 507 | Ineligible merchandise stays outside the discount base |
| D05 | 0 | 499 | 0 | 499 | No eligible merchandise |
| D06 | 6 + 6 | 0 | 2 | 10 | Multi-line control: subtotal and per-line rounding agree |
| D07 | 3 + 3 | 0 | 1 | 5 | Subtotal rounding differs from per-item rounding, which would give 0 + 0 |

## Run the fixture

Save the block as `discount_fixture.py` and run `python3 discount_fixture.py`. A mismatch raises an assertion with the case ID and both amounts. The expected pairs are written independently of the model.

```python
cases = [
    ('D01', [9], 0, (1, 8)),
    ('D02', [10], 0, (2, 8)),
    ('D03', [11], 0, (2, 9)),
    ('D04', [10], 499, (2, 507)),
    ('D05', [], 499, (0, 499)),
    ('D06', [6, 6], 0, (2, 10)),
    ('D07', [3, 3], 0, (1, 5)),
]


def totals(eligible_items, ineligible):
    eligible = sum(eligible_items)
    discount = (eligible * 15 + 50) // 100
    return discount, eligible + ineligible - discount


for case_id, items, excluded, expected in cases:
    actual = totals(items, excluded)
    assert actual == expected, (case_id, actual, expected)
print(f'{len(cases)} fixture checks passed')
```

For a manual checkout test, record the eligible line amounts, discount line and pre-tax total at the cart and review screens. If the two screens differ, keep the same cart and record both values before changing the promo or refreshing.
