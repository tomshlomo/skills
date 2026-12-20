# Testing

## Test observable behavior

Exercise observable behavior through the public API. Test an internal helper directly when it contains complex logic that's hard to exercise through that API.

## Avoid redundant tests and assertions

Add tests for distinct behaviors or failure modes. Skip type assertions that only repeat what the type checker already verifies. Test runtime type validation when it's part of the behavior, such as rejecting malformed input at an application boundary.

## Test the behavior your code owns

Rely on dependencies' own tests for their documented behavior. Cover your configuration, custom logic, and integration with a dependency when those choices affect what callers observe.

## Prefer standalone pytest functions

Follow the repository's testing conventions. When it leaves the choice open, write tests as plain pytest functions.

## Use fixtures for test setup

Prefer focused pytest fixtures for setup, teardown, and shared test data.

## Production code quality

Never sacrifice the simplicity, readability, or maintainability of production
code to make tests easier to write. Design production code on its own merits
and adapt the tests to that design.

For example, adding a dependency parameter solely so a test can pass a mock
makes the production API more complex for the sake of the test.

## Prefer real dependencies when practical

Use an isolated test instance, such as a local or containerized database or Redis, so the test exercises your actual integration.

## Mock at the lowest practical boundary

Set up the mock in a fixture and replace only the external operation the test needs to control. For example, stub the AWS SDK operation and let your wrapper and application code run as usual.

## Group related assertions in one test

When checks share essentially the same setup and exercise the same scenario, run the operation once and assert the related outcomes together.

## Parametrize variations of the same test

Use `pytest.mark.parametrize` when cases share the same test logic and vary
only in their inputs or expected results. This keeps the test logic in one
place and lets pytest report each case separately.
