# CSV QA: preserve text across export and re-import

A local Python fixture for testing CSV quoting and text fidelity. All rows are synthetic; no product export or spreadsheet was tested.

## Contract

Export `record_id` and `note` as UTF-8 CSV with a header, one record per ID, and text fields preserved exactly when read with a CSV parser. A line break in a note is part of the field, not evidence that the export contains another record. IDs are strings: `0017` and `17` are different records.

| Record ID | Note shape | Expected after parsing |
| --- | --- | --- |
| `0017` | Contains a comma | One note field; comma retained |
| `17` | Contains paired double quotes | Quotes retained |
| `0020` | Two lines | One note field with a line break |
| `0021` | Accented characters | UTF-8 text preserved |

## Run the fixture

Save as `csv_round_trip.py` and run `python3 csv_round_trip.py`.

```python
import csv
import io

rows = [('0017', 'red, blue'), ('17', 'Status: "Ready"'),
        ('0020', 'first line\nsecond line'), ('0021', 'café à Paris')]
buffer = io.StringIO(newline='')
writer = csv.writer(buffer)
writer.writerow(('record_id', 'note'))
writer.writerows(rows)
raw = buffer.getvalue().encode('utf-8')
reader = csv.DictReader(io.StringIO(raw.decode('utf-8'), newline=''))
actual = list(reader)
assert reader.fieldnames == ['record_id', 'note']
assert len(actual) == len(rows)
for got, (record_id, note) in zip(actual, rows):
    assert got == {'record_id': record_id, 'note': note}, got
print('6 CSV round-trip checks passed')
```

For a product run, parse the actual file before comparing fields. If the parsed IDs match but spreadsheet display drops the leading zero, report spreadsheet import behavior separately from a CSV export defect. Save a redacted raw example and the parsed row in the evidence.
