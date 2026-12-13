---
name: testing
description: How to test code with TDD, unit tests, integration tests and browser tests. Use when implementing any feature or bug fix, writing or reviewing tests, or setting up a test suite or CI.
---

# Testing

## TDD

Write the test first.

1. **Red:** write a failing test that describes the behavior.
2. **Green:** write the least code that makes it pass.
3. **Refactor:** clean up with the tests green, following the `simple-code` skill.

A bug fix starts with a test that reproduces the bug.

## What every ticket needs

- **Unit tests** for each service object and any model logic. They are fast and cover the edge cases.
- **Integration tests** for the request path: controller, service and database together, including the Inertia response.
- **Browser tests** where the behavior lives in the UI. Use a headless driver, or Playwright, to drive the real page the way a user would. Cover the main flow of the feature, not every permutation.

No ticket is complete with only one of these levels when more apply.

## Rules

- Test behavior, not implementation. A refactor should not break tests.
- Each test sets up its own data and does not depend on another test or on run order.
- Replace external services with their adapter's fake; never call a real third-party API from the suite.
- The full suite and lint run locally before every push, and in GitHub Actions on every push and PR.
