# Testing

Choose the scope first. For a test review, trace the requested behaviors through existing tests and run relevant safe checks. For Code Quality verification, start with changed behavior and affected callers. For a run-only request, keep the exact selection and report execution evidence. Skip a broader audit unless requested.

1. Before any execution, apply the relevant framework checks in step 3 and verify [runner selection and isolation](execution.md). Consult [PHPUnit](phpunit.md), [Pest](pest.md) or the project's own runner instructions as applicable. Continue manual review if execution is blocked.
2. In a review, map [scenarios and test levels](scenarios.md), evaluate [assertions, fixtures and doubles](test-quality.md) and check [repeatability](reliability.md). Follow [database and service boundaries](integration.md) where applicable.
3. Apply [Laravel](frameworks/laravel.md) or [Symfony](frameworks/symfony.md) checks only to relevant components.
4. Interpret [coverage and CI evidence](coverage.md) within the measured scope. Use [regression and characterization cases](regression.md) to describe the smallest useful verification for each finding.
5. Use the [shared report](../reporting.md). Stop after reporting. Only explicit follow-up approval covering test edits permits adding or changing tests.
