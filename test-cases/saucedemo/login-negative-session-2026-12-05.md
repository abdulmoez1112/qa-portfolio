# Login negative and access-control checks - saucedemo.com, 5 Dec 2026

Session covering login error handling and direct-URL access. Ran in Chrome,
desktop viewport. Error text read from the page after each attempt.

## Results

| # | Input | Expected | Actual | Status |
|---|-------|----------|--------|--------|
| 1 | locked_out_user, correct password | Login refused with a clear message | "Epic sadface: Sorry, this user has been locked out." Stayed on login page | PASS |
| 2 | standard_user, wrong password | Login refused | "Username and password do not match any user in this service" | PASS |
| 3 | Both fields empty | Username required | "Username is required" | PASS |
| 4 | Username only, no password | Password required | "Password is required" | PASS |
| 5 | STANDARD_USER (upper case), correct password | Usernames are case sensitive, refused | "Username and password do not match any user in this service" | PASS |
| 6 | Open /inventory.html directly while logged out | Redirect to login with a message | Back on login page: "You can only access '/inventory.html' when you are logged in." | PASS |

## Notes

- Check 2 and check 5 return the same generic message, which is good
  practice: the app does not reveal whether the username or the password was
  wrong, so it does not help someone guess valid usernames.
- Check 1 is different: the locked-out message confirms that the account
  exists. For a demo app with published usernames that is fine. In a real app
  this would be a user-enumeration question to raise with the product owner.
- Validation order: with both fields empty the app reports the username
  first. Only one error shows at a time.
- Not covered: leading/trailing spaces in the username, very long input,
  paste of special characters, rate limiting after many failed attempts.
  Follow-up ideas for a later session.
- Session state: no login succeeded, nothing to clean up.
