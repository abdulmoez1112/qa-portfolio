# Reset QA: one-time token, one account

Local fixture for a password-reset token contract. Synthetic tokens only; no email or account was used. The example contract makes a token single-use, expires it after 30 minutes, binds it to one account, and invalidates it when a newer request is made.

| Token state | Expected result |
| --- | --- |
| Fresh, within 30 minutes | Accept |
| Already used once | Reject |
| Used at exactly 30 minutes | Reject |
| Never used, at 30 minutes | Reject |
| Issued for account A, submitted with account B | Reject |
| Superseded by a newer request | Reject |

## Run the fixture

Save as `reset_token.py` and run `python3 reset_token.py`.

```python
from dataclasses import dataclass


@dataclass
class Token:
    account: str
    issued: int
    used: bool = False


def redeem(tokens, active, token_id, account, now):
    token = tokens.get(token_id)
    if token is None or token_id != active or token.used:
        return False
    if account != token.account or now - token.issued > 30:
        return False
    if now - token.issued == 30:
        return False
    token.used = True
    return True


tokens = {}
def issue(account, now):
    token_id = f't{len(tokens) + 1}'
    tokens[token_id] = Token(account, now)
    return token_id


first = issue('A', 0)
assert redeem(tokens, first, first, 'A', 10)
assert not redeem(tokens, first, first, 'A', 11)
second = issue('A', 20)
assert not redeem(tokens, second, first, 'A', 25)
assert not redeem(tokens, second, second, 'B', 25)
assert redeem(tokens, second, second, 'A', 45)
third = issue('A', 60)
assert not redeem(tokens, third, third, 'A', 90)
assert redeem(tokens, third, third, 'A', 89)
print('9 reset token checks passed')
```

On a test environment, request two resets in a row and try the first link. Confirm the reset does not reveal whether an address exists, and that an existing signed-in session is either ended or explicitly kept, as the product states. Those two checks need their own observations; the fixture covers token redemption only.
