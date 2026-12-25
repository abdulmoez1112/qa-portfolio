# Shipping QA: threshold after discounts

Offline practice fixture for a shipping quote. Synthetic cents only, with no carrier or live cart. In this example, free shipping applies when merchandise after discounts is at least 5000 cents. Tax and shipping itself do not count toward the threshold. The fallback quote is 599 cents.

| Merchandise cents | Discount cents | Tax cents | Expected shipping cents |
| ---: | ---: | ---: | ---: |
| 4999 | 0 | 0 | 599 |
| 5000 | 0 | 0 | 0 |
| 5001 | 0 | 0 | 0 |
| 5500 | 501 | 0 | 599 |
| 5500 | 500 | 0 | 0 |
| 4800 | 0 | 384 | 599 |

## Run the fixture

Save as `shipping.py` and run `python3 shipping.py`.

```python
def quote(merchandise, discount, tax):
    net = merchandise - discount
    shipping = 0 if net >= 5000 else 599
    return shipping, net + tax + shipping


cases = [(4999, 0, 0, (599, 5598)), (5000, 0, 0, (0, 5000)),
         (5001, 0, 0, (0, 5001)), (5500, 501, 0, (599, 5598)),
         (5500, 500, 0, (0, 5000)), (4800, 0, 384, (599, 5783))]
for subtotal, discount, tax, expected in cases:
    assert quote(subtotal, discount, tax) == expected, (subtotal, discount, tax)
print('6 threshold and quote checks passed')
```

For a staging run, hold the destination and shipping method fixed. Apply the coupon that takes eligible merchandise from 5500 to 4999 cents, confirm the new shipping line and total, then remove it and confirm free shipping returns. Destination rules and excluded items need their own test data.
