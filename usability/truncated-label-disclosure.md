# Long labels: truncation that can still be read

Local fixture for a card list with fixed-width labels. It uses synthetic strings, not a rendered page. The example contract keeps one visible line of at most 20 characters ending in an ellipsis, and exposes the full value on focus as well as hover, so a keyboard user can read it.

| Label length | Expected display | Full text reachable by keyboard |
| --- | --- | --- |
| Fits exactly | Whole label, no ellipsis | Not applicable |
| One character over | Ellipsis at the end | Yes |
| Very long, no spaces | Ellipsis, does not widen the card | Yes |
| Full text equals display text | No tooltip | Not applicable |

## Run the fixture

Save as `truncate.py` and run `python3 truncate.py`.

```python
WIDTH = 20


def display(label):
    if len(label) <= WIDTH:
        return label, False
    return label[:WIDTH - 1] + '…', True


def reachable(label):
    shown, truncated = display(label)
    return truncated and label != shown.rstrip('…')


cases = [('Desk lamp', 'Desk lamp', False),
         ('Desk lamp with brass arm', 'Desk lamp with bras…', True),
         ('Supercalifragilisticexpialidocious', 'Supercalifragilisti…', True)]
for label, expected_shown, expected_truncated in cases:
    shown, truncated = display(label)
    assert (shown, truncated) == (expected_shown, expected_truncated), label
    assert len(shown) <= WIDTH, label
assert not reachable('Desk lamp')
assert reachable('Desk lamp with brass arm')
assert reachable('Supercalifragilisticexpialidocious')
print('5 truncation checks passed')
```

In a browser run, check the card width did not change, then tab to the label and confirm the full text is available without a mouse. Compare the tooltip text with the stored value, since a truncated tooltip that repeats the cut text looks fixed but is not.
