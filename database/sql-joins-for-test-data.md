# SQL joins for building test data

Reference notes on using joins to find, build and verify test data in a
relational database. This is a reference document, not a record of a test run.
Always run these against a test or staging database, never production.

## Why joins matter for QA

Most test questions are really join questions:

- "Which users have no orders?" - users LEFT JOIN orders, keep NULLs.
- "Which order has a different total than the sum of its lines?" - orders
  JOIN order_lines with a GROUP BY comparison.
- "Give me 5 customers with at least 2 completed payments" - a join plus
  aggregation filter.

If you can write the join, you can find the exact rows a test needs and
prove a bug with one query.

## The four joins you actually use

```sql
-- INNER JOIN: only rows that exist on both sides.
SELECT o.id, o.total, c.email
FROM orders o
JOIN customers c ON c.id = o.customer_id;

-- LEFT JOIN: everything on the left, NULLs where the right side is missing.
-- The classic "find orphans" tool.
SELECT c.id, c.email
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;          -- customers with no orders

-- SELF JOIN: a table joined to itself.
-- Find duplicate emails in the same table.
SELECT a.id, b.id, a.email
FROM users a
JOIN users b ON a.email = b.email AND a.id < b.id;

-- Cross-row comparison with GROUP BY.
SELECT o.id, o.total, SUM(l.qty * l.price) AS lines_total
FROM orders o
JOIN order_lines l ON l.order_id = o.id
GROUP BY o.id, o.total
HAVING o.total <> SUM(l.qty * l.price);   -- totals that disagree
```

## Finding the right test rows

Write one query per persona you need:

- New user: users with created_at today and zero orders.
- Active buyer: 3+ orders in the last month, at least one refunded.
- Edge case: order with many lines, or a customer with an unusual name
  (apostrophe, emoji, very long).

Save the ids the query returns and reference them by id in the test, not by
"the first row", so the test survives other data changing.

## Verifying a bug with a join

When the UI shows something wrong, one query usually settles what the
database actually holds:

- UI shows an order total of $0: join orders to order_lines and compare
  stored total vs computed total (query above).
- UI shows a user twice: self-join on the natural key to confirm duplicates.
- Deleted item still visible: LEFT JOIN the child table and look for rows
  whose parent is gone (soft-delete flag vs hard delete).

Attach the query and its output to the bug report. A developer can rerun it
in seconds, which is worth more than a paragraph of description.

## Safety rules

- Read-only by default. SELECT first; only INSERT/UPDATE/DELETE in a
  throwaway environment, and prefer a transaction you can ROLLBACK.
- Never test against production data, and never copy production personal
  data into a test database without it being masked.
- Beware JOIN multiplication: joining two one-to-many tables can duplicate
  rows and make SUMs wrong. Count rows before and after the join.
- NULL never equals NULL: use IS NULL, not = NULL, and remember a JOIN on a
  nullable key silently drops those rows.
