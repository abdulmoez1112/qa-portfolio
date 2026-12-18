# Export QA: zero, missing and no rows

This offline SQLite and CSV fixture distinguishes valid zeroes from unknown values and empty selections. It uses synthetic records and does not test a live export.

## Contract

An empty numeric cell in the CSV means unknown; `0` is a known numeric result. Average only known values. A filtered export with no rows has a header and no data lines. An aggregate with no known values stays blank rather than displaying zero. Confirm these rules with the product owner before comparing a real export.

| Selection | Rows | Known values | Average |
| --- | ---: | ---: | --- |
| North: `0`, blank, `10` | 3 | 2 | 5 |
| South: blank | 1 | 0 | Blank |
| West: no records | 0 | 0 | Blank |

## Run the fixture

Save as `metric_export.py` and run `python3 metric_export.py`.

```python
import csv
import io
import sqlite3

db = sqlite3.connect(':memory:')
db.executescript('''
CREATE TABLE readings (id INTEGER PRIMARY KEY, region TEXT, score INTEGER);
INSERT INTO readings VALUES (1,'North',0),(2,'North',NULL),
                            (3,'North',10),(4,'South',NULL);
''')
for region, expected in [
    ('North', (3, 2, 5.0)), ('South', (1, 0, None)), ('West', (0, 0, None))
]:
    actual = db.execute('''
        SELECT COUNT(*), COUNT(score), AVG(score) FROM readings WHERE region=?
    ''', (region,)).fetchone()
    assert actual == expected, (region, actual)


def export(region):
    buffer = io.StringIO(newline='')
    writer = csv.writer(buffer)
    writer.writerow(('id', 'score'))
    writer.writerows(db.execute('''
        SELECT id, score FROM readings WHERE region=? ORDER BY id
    ''', (region,)))
    buffer.seek(0)
    return list(csv.reader(buffer))


assert export('North') == [['id', 'score'], ['1', '0'], ['2', ''], ['3', '10']]
assert export('South') == [['id', 'score'], ['4', '']]
assert export('West') == [['id', 'score']]
print('6 null and export checks passed')
```

For a manual check, inspect the raw CSV before opening it in a spreadsheet, which may coerce data types. Compare the dashboard's known-value count and average with the export from the same filter.
