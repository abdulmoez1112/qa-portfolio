# Cursor pagination: inserting or deleting between pages must not skip or repeat

Runnable local fixture for a keyset-paginated list ordered newest first. No database or API was used; the rows are synthetic. The assumed contract: the cursor marks the position of the last row returned, not an offset, so rows inserted or deleted between requests do not move the page boundary; a cursor whose anchor row has since been deleted still resumes from that position; and the last page returns no cursor.

| Case | Action | Expected |
| --- | --- | --- |
| First page | Page size 3 over 7 rows | Rows 7, 6, 5, cursor on row 5 |
| Insert at the head | A newer row arrives after page 1 | Page 2 is 4, 3, 2 with no repeat and without the new row |
| Delete behind the cursor | Row 6 removed after page 1 | Page 2 is still 4, 3, 2 |
| Delete the anchor row | The cursor's own row is removed | Next page continues with 5, 4 |
| Walk with an insert mid-way | Two rows per page, a row inserted after round 2 | Every original row visited exactly once |
| Empty result | No rows at all | Empty page, no cursor |
| Past the end | Cursor from the final row | Empty page, no cursor, no error |

## Run the fixture

Save the block as `cursor_pagination.py` and run `python3 cursor_pagination.py`.

```python
def item(created_at, iid):
    return {'created_at': created_at, 'id': iid}


def page(all_items, cursor, size):
    """Keyset pagination: newest first by (created_at, id) descending."""
    ordered = sorted(all_items, key=lambda i: (i['created_at'], i['id']), reverse=True)
    if cursor is not None:
        ordered = [i for i in ordered if (i['created_at'], i['id']) < tuple(cursor)]
    chunk = ordered[:size]
    next_cursor = None
    if len(ordered) > size and chunk:
        next_cursor = [chunk[-1]['created_at'], chunk[-1]['id']]
    return chunk, next_cursor


def ids(chunk):
    return [i['id'] for i in chunk]


def seed():
    return [item('2027-01-01T10:00:00', 1), item('2027-01-01T11:00:00', 2),
            item('2027-01-01T12:00:00', 3), item('2027-01-01T13:00:00', 4),
            item('2027-01-01T14:00:00', 5), item('2027-01-01T15:00:00', 6),
            item('2027-01-01T16:00:00', 7)]


cases = []
data = seed()

p1, c1 = page(data, None, 3)
cases.append(('first page newest three', ids(p1) == [7, 6, 5] and c1 == ['2027-01-01T14:00:00', 5]))

# new item inserted at the head after page one
data.append(item('2027-01-01T17:00:00', 8))
p2, c2 = page(data, c1, 3)
cases.append(('insert at head causes no duplicate', ids(p2) == [4, 3, 2]
              and not set(ids(p2)) & set(ids(p1)) and 8 not in ids(p2)))

# item from page one deleted after paging
data = [i for i in data if i['id'] != 6]
p2b, _ = page(data, c1, 3)
cases.append(('delete behind the cursor skips nothing', ids(p2b) == [4, 3, 2]))

# cursor anchor itself deleted
data2 = seed()
_, cur = page(data2, None, 2)
data2 = [i for i in data2 if i['id'] != 6]
p3, _ = page(data2, cur, 2)
cases.append(('deleted anchor still continues', ids(p3) == [5, 4]))

# full traversal with inserts during the walk
data3 = seed()
seen, cursor, rounds = [], None, 0
while rounds < 10:
    chunk, cursor = page(data3, cursor, 2)
    seen.extend(ids(chunk))
    rounds += 1
    if rounds == 2:
        data3.append(item('2027-01-01T17:30:00', 9))
    if cursor is None:
        break
cases.append(('traversal visits every original item once',
              sorted(seen) == [1, 2, 3, 4, 5, 6, 7] and len(seen) == len(set(seen))))

# empty result
empty, cur_empty = page([], None, 3)
cases.append(('empty set returns no cursor', empty == [] and cur_empty is None))

# last page and beyond
data4 = seed()
last, cur_last = page(data4, ['2027-01-01T12:00:00', 3], 10)
beyond, cur_beyond = page(data4, cur_last, 3) if cur_last else page(data4, ['2027-01-01T10:00:00', 1], 3)
cases.append(('last page has no cursor and beyond is empty',
              ids(last) == [2, 1] and cur_last is None and beyond == [] and cur_beyond is None))

failed = [name for name, ok in cases if not ok]
assert not failed, failed
print(f'{len(cases)} cursor pagination checks passed')
```

The fixture models the query, not the endpoint. A real check should also cover ties on the sort column (the cursor needs the id as a tiebreaker, which this fixture includes), a cursor that has been tampered with or belongs to another filter, and a page size change mid-walk. Offset pagination has the opposite failure: inserts shift the boundary and rows repeat, which is the reason for keyset paging in the first place.
