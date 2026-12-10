# Test data management

Reference notes on managing test data over the life of a project. This is a reference document, not a test run. For a checklist of which data types to have ready, see checklists/test-data-checklist.md.

## Why it deserves attention

Most flaky tests and most "works on my machine" arguments are data problems in disguise. If the data behind a test is not controlled, the test result means little, and a failed run sends people hunting for a bug that is really stale or missing data.

## Sources of test data

- **Synthetic (hand-made or generated).** Full control, no privacy risk. Best default for new features and boundary testing. Cost: someone has to build and maintain it, and it can drift away from what real data looks like.
- **Copied production data.** Realistic shapes and volumes. Must be anonymized or masked before it lands anywhere non-production: names, emails, phone numbers, addresses, payment details, IDs. Masking must be irreversible.
- **API-seeded data.** Created through the app's own API at test setup time. Slower than direct database inserts but exercises real validation rules, so the data is always legal.
- **Production replay.** Real requests replayed into a test environment. Powerful for load and regression work, heaviest to run, and the same privacy rules apply.

## Rules that pay off

- Every test that needs specific data either creates it or finds it by a stable, unique key. Never depend on "the third row in the table".
- Separate creator from consumer: a test should not depend on data left behind by another test. Shared fixture data is read-only.
- Automate cleanup. Data created by automated tests should be deleted by the same run, or live in a resettable environment.
- Version the fixtures alongside the tests. When the schema changes, the fixtures change in the same commit.
- Keep one known-good baseline dataset that can rebuild a fresh environment end to end. Measure how long the rebuild takes; if it takes hours, nobody will do it and environments will rot.

## Data states worth keeping ready

- Empty: a fresh account or tenant with nothing in it.
- Minimal: one of each important entity.
- Typical: a realistic spread, the everyday case.
- Heavy: volume for performance and pagination checks.
- Corrupt edge set: boundary values, unicode, missing optional fields, old-format records. Keep this separate so it does not pollute the typical set.

## Refresh and retirement

Test data goes stale silently: records reference deleted entities, expired sessions, old formats. Review the baseline dataset on a fixed cadence, retire data nobody runs against anymore, and treat "nobody knows what this fixture is for" as a reason to delete it, not to keep it.
