# Security quick checks for web apps (OWASP oriented)

Reference checklist of fast, manual security checks a QA can run without
security tooling. This is a reference document, not a record of a test run.
For anything beyond these basics, involve someone with security expertise.

## Input handling

- Type `<script>alert(1)</script>` into every text field and search box, then
  check whether it renders as text or executes. Reflected execution = XSS.
- Try `' OR '1'='1` in login and search fields. An unexpected login or a
  database error page means the input reaches a query unescaped.
- Paste a very long string (10k+ characters) into fields. Watch for crashes,
  truncated storage, or layout breakage.
- Upload fields: try renaming a .txt to .jpg, and try uploading an .html or
  .svg file. Check what the site accepts and how it serves the file back.

## Authentication and session

- After logout, press the browser Back button. You should not be able to act
  as the logged-in user; cached pages should at most be read-only.
- Copy the session cookie value (dev tools), log out, and replay the old
  cookie in a fresh request if you know how. A still-valid session after
  logout is a finding.
- Check password fields: no autocomplete on sensitive fields where policy
  forbids it, password never shown in the URL, and no password in server
  responses or page source.
- Try obvious weak passwords on a test account if the app allows self-signup:
  does it accept "password123"?

## Access control

- Log in as a low-privilege user, note a URL only admins should reach, and
  open it directly. You should get a 403 or a redirect, not the page.
- Change an id in a URL or request (e.g. /orders/123 to /orders/124) and see
  whether another user's data appears. This is IDOR and is common.
- Check that hiding a button is not the only protection: call the action
  anyway from the URL or dev tools.

## Data exposure

- Open dev tools Network tab during login and checkout. Credentials and card
  data must never travel in a URL query string.
- View page source on a few pages. Look for API keys, internal comments,
  debug flags, or email addresses that should not ship to the browser.
- Error pages: force a 404 and, if possible, a 500. They should not show
  stack traces, framework versions, or file paths.
- Check that API responses do not include fields the UI never shows, like
  password hashes, internal ids, or other users' data in list endpoints.

## Transport and headers

- The whole site should be HTTPS, including images and scripts. Mixed
  content warnings in dev tools are a finding.
- Login and payment pages over plain HTTP are critical findings.
- Quick header check in dev tools: look for Strict-Transport-Security,
  X-Content-Type-Options: nosniff, and a Content-Security-Policy on
  sensitive pages. Missing headers are usually low severity but worth noting.

## Rate limiting and abuse

- Submit the login form 10-20 times quickly with a wrong password. Is there
  a lockout, captcha, or slowdown? None at all is worth reporting.
- Repeat a one-time action (coupon, vote, password reset email) several
  times. Does it apply more than once?

## What to do with findings

- Report security issues privately, never in a public issue tracker.
- Include exact steps, the account role used, and the request/response if
  you captured it. Do not include real user data you encountered.
- If you find another user's data during testing, stop, capture the minimum
  evidence, and escalate before continuing.
