# Quantity field: validate text without changing the saved value

Runnable local fixture for an editable quantity. No browser or inventory service was used. The sample UI accepts decimal digits only after trimming surrounding spaces and saves an integer from 1 through the current stock limit. Invalid input keeps the prior saved quantity and leaves the typed draft available for correction. Leading zeroes are allowed by this example.

| Draft input | Stock | Expected commit |
| --- | ---: | --- |
| ` 04 ` | 5 | Save 4 |
| `5` | 5 | Save 5 |
| `6` | 5 | Reject: above stock |
| `0` | 5 | Reject: below minimum |
| `2.0` or `+2` | 5 | Reject: not digits only |
| Empty or whitespace | 5 | Reject: missing |
| `2` after stock drops to 1 | 1 | Reject: use current stock |

## Run the fixture

Save the block as `quantity_text.py` and run `python3 quantity_text.py`.

```python
def commit(saved, raw, stock):
    text = raw.strip()
    if not text:
        return saved, 'missing'
    if not text.isascii() or not text.isdigit():
        return saved, 'digits only'
    n = int(text)
    if n < 1:
        return saved, 'minimum 1'
    if n > stock:
        return saved, 'above stock'
    return n, None


cases = [(' 04 ', 5, (4, None)), ('5', 5, (5, None)),
         ('6', 5, (3, 'above stock')), ('0', 5, (3, 'minimum 1')),
         ('2.0', 5, (3, 'digits only')), ('+2', 5, (3, 'digits only')),
         ('', 5, (3, 'missing')), ('   ', 5, (3, 'missing')),
         ('2', 1, (3, 'above stock'))]
for text, stock, expected in cases:
    assert commit(3, text, stock) == expected, (text, stock)
print('9 quantity text checks passed')
```

For a UI run, compare the field's draft, the saved quantity and the extended line price after pressing Enter or leaving the field, depending on the product's rules. Also check that correcting invalid input clears the error. This fixture checks the saved value and reason only; textbox retention, very long input, localized digits and announcement behavior need separate tests.
