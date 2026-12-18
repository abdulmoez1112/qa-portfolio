# Reporting QA: a join can inflate totals

This runnable SQLite fixture uses synthetic orders to test a revenue report's row grain. It does not query a live application.

## Expected result

Count each paid order once and sum its stored order total. Adding a line-item table for display must not change either figure. Include a zero-line paid order as a deliberate data-quality fixture so an inner join cannot silently drop it. Do not include canceled orders.

| Order | Status | Total in cents | Line rows |
| --- | --- | ---: | ---: |
| 1 | Paid | 1200 | 2 |
| 2 | Paid | 1200 | 1 |
| 3 | Canceled | 500 | 1 |
| 4 | Paid | 700 | 0 |

Expected: **3 orders, 3100 cents**. Two paid orders have the same total, so `SUM(DISTINCT total_cents)` is not a safe fix.

## Run the fixture

Save the block as `rollup.py` and run `python3 rollup.py`.

```python
import sqlite3

db = sqlite3.connect(':memory:')
db.executescript('''
CREATE TABLE orders (id INTEGER PRIMARY KEY, status TEXT, total_cents INTEGER);
CREATE TABLE lines (id INTEGER PRIMARY KEY, order_id INTEGER);
INSERT INTO orders VALUES (1,'paid',1200),(2,'paid',1200),
                          (3,'canceled',500),(4,'paid',700);
INSERT INTO lines VALUES (1,1),(2,1),(3,2),(4,3);
''')
correct = db.execute('''
    SELECT COUNT(*), SUM(total_cents) FROM orders WHERE status='paid'
''').fetchone()
assert correct == (3, 3100), correct
joined = db.execute('''
    SELECT COUNT(*), SUM(total_cents), SUM(DISTINCT total_cents)
    FROM orders JOIN lines ON lines.order_id=orders.id WHERE status='paid'
''').fetchone()
assert joined[0] == correct[0]  # One duplicate masks one missing order.
assert joined[1] == 3600
assert joined[2] == 1200
print('4 reporting grain checks passed')
```

When reproducing in a test environment, compare the ordered set of contributing order IDs and the aggregate amount. A matching row count alone is not evidence of a correct report.
