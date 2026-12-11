# Test environment readiness

Reference notes on what makes a test environment actually ready before a test cycle starts. This is a reference document, not a test run.

## Why a readiness check

A large share of "defects" filed in the first days of a cycle turn out to be environment problems: old build, wrong config, missing data, expired certificates. Every one of those costs a report, a triage pass, and a developer look before anyone notices it was the environment. A short readiness check before the cycle starts is cheaper.

## Readiness areas

### Build and deployment

- The build under test is deployed, and you can prove which version it is (version string, build number, commit hash shown in the app or an endpoint).
- All services the feature touches are deployed, not just the front end.
- Feature flags match the test scope: flags on for what you test, and you know the state of the rest.

### Configuration

- Environment config matches the test plan: URLs, integrations, timeouts, limits.
- Third-party integrations point at sandboxes or mocks, never at production services.
- Mail/SMS either goes to a capture tool or to addresses the team controls.

### Data

- The baseline dataset is loaded and verified (see reference/test-data-management.md).
- Test accounts exist, passwords work, and roles/permissions match what the cases need.
- Leftover data from the last cycle is cleaned or known.

### Access and tooling

- Everyone on the cycle can log in: app, admin panels, logs, bug tracker.
- Log access works and logs actually capture the level you will need for debugging.
- Monitoring or dashboards for the environment are visible to the testers.

### Stability

- A short smoke pass on the core flows comes back green (see checklists/smoke-and-sanity-checklist.md).
- The environment is reserved: nobody else deploys to it or resets it mid-cycle without telling the testers.

## The readiness gate

Keep it lightweight: a one-page list of the items above, a named owner per item, and a go/no-go note. Fifteen minutes of checking beats two days of false defects. When an item fails, fix the environment first and restart the smoke pass; do not start the cycle on a yellow environment and hope.

## During the cycle

- Note the build version on every bug report. The first question on any defect is "which build".
- If the environment must be rebuilt or data reset mid-cycle, tell the whole team and record which test results came from before the reset.
- Watch for environment drift: config changed by other teams, disk filling up, certificates expiring mid-cycle.
