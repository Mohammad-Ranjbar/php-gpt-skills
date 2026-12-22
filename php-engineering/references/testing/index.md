# Testing

For a standalone test review, map requested behavior to existing tests and identify missing cases. For Code Quality verification, focus on affected behavior and shared contracts. For a request to run specific tests, respect the requested selection.

Discover the installed runner, actual PHP runtime, Composer scripts, CI command, test suites and configuration. Distinguish documented coverage gaps from measured coverage. Record filters, executed counts, skips and failures when available. Separate test failures from environment or bootstrap errors. Report results using the [shared format](../reporting.md) under the parent skill's approval rules.

**Tests.** Run affected tests with the existing PHPUnit, Pest, or project runner when the test environment is available and safe. Expand to the suite when the change crosses shared contracts or the request covers the whole project. After authorized fixes, rerun affected checks and verify that the diff stays within scope.

Inspect runner hooks, application bootstrap, database reset behavior, network calls and cache locations before execution. Use disposable data and isolated services. If isolation cannot be established, document the missing coverage and review tests manually.

Check assertions against observable outcomes, including persisted changes and side effects. Identify empty or weak assertions, over-mocking, order dependence, shared state, clock dependence and flaky cases. Cover relevant boundaries, nulls, denied requests, failures, retries and concurrent operations.

In the report, describe the smallest test that distinguishes the defect from correct behavior. Only after approval covering test changes, add regression tests for a fix or characterization tests for a refactor. For fixes seek a failing case before and a passing case after. For refactors verify equivalent outcomes on both versions. Distinguish proposed tests, executed tests, mocks and live integrations.
