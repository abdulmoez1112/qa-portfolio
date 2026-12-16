# Partial refunds: track the missing penny

Practice fixture for reconciling multiple partial refunds. This exercises a local reference model with synthetic cents only. It does not test a payment provider or submit refunds.

## Rule under test

The order has three equal-price units at $10 each and a $1 order discount. The paid total is $29.00. The example policy assigns the extra cent to the first two original units: A = $9.67, B = $9.67, C = $9.66. Store that allocation at purchase time. Refund the amount stored for the returned unit, rather than rounding $29/3 separately on each request. Other allocation policies are valid if specified. Shipping, tax and processor timing are out of scope.

| Case | Return sequence | Expected refund cents | Expected remaining paid cents |
| --- | --- | --- | --- |
| R01 | A, B, C | 967, 967, 966 | 0 |
| R02 | C, A, B | 966, 967, 967 | 0 |
| R03 | B only | 967 | 1933 |
| R04 | A, repeat the same A request, then C | 967, 0 new cents, 966 | 967 |

## Run the fixture

Save the block as `refund_fixture.py` and run `python3 refund_fixture.py`. In this model, a repeated request credits zero *additional* cents; a real system may replay the original response without posting another credit.

```python
paid = 2900
allocation = {'A': 967, 'B': 967, 'C': 966}
cases = [
    ('R01', 'ABC', [967, 967, 966], 0),
    ('R02', 'CAB', [966, 967, 967], 0),
    ('R03', 'B', [967], 1933),
    ('R04', 'AAC', [967, 0, 966], 967),
]


def refund_sequence(units):
    seen = set()
    credits = []
    for unit in units:
        credits.append(0 if unit in seen else allocation[unit])
        seen.add(unit)
    return credits


assert sum(allocation.values()) == paid
for case_id, returns, expected_credits, expected_balance in cases:
    actual = refund_sequence(returns)
    assert actual == expected_credits, (case_id, actual)
    assert paid - sum(actual) == expected_balance, case_id
print(f'{len(cases)} refund sequence checks passed')
```

On a sandbox, compare the original paid amount with settled credits and the remaining refundable balance after each return. Keep order and refund identifiers in private evidence, and record pending refunds separately from settled credits. Use a fresh order when changing the return order so the two sequences are comparable.
