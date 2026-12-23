---
name: php-engineering
description: Review PHP projects and changes for code quality or testing. Use for PHP code review, version compatibility, migration readiness, deprecations, modernization, formatting, static analysis, unused code, performance, test quality, flaky tests, coverage gaps, regression scenarios or safe PHPUnit and Pest runs. Report first and edit only after explicit follow-up approval.
---

# PHP Engineering

## Choose the requested work

Use one or both guides according to the request. A follow-up approval inherits the original report and scope.

- [Code Quality](references/code-quality/index.md) for general PHP code reviews and focused checks of production code, standards, compatibility, framework behavior, maintainability, dependencies or failure handling. Include relevant test verification.
- [Testing](references/testing/index.md) for test reviews, scenario gaps, coverage reports, flaky test diagnosis and running existing tests. For testing alone, inspect production code only to understand expected behavior. Skip unrelated formatting and static analysis.
- For combined requests, share environment discovery, run overlapping checks once and merge evidence into a single report. If no goal can be inferred, ask which area to review.

## Approval boundary

Every new review starts in report-only mode, even when the initial request includes fixing, formatting or modernizing code. Deliver the report in chat and end the turn. Only explicit user approval **after that report** permits edits to the reviewed project. An initial request, a progress message, silence or a request for explanation cannot authorize edits.

Preserve the original working tree, including staged, unstaged and untracked work. Record its state before and after checks when possible. Do not write patches, tests, configuration, reports or dependencies into the project during review. Inspect scripts, plugins, bootstrap files and hooks for side effects. Use installed tools in verified non-writing modes, redirect caches and reports outside the repository or use an isolated disposable copy. Keep untrusted code isolated from real credentials and services. If unsafe or unavailable, report the blocker and continue independent checks. Never reset user work.

## Scope and evidence

- Start with repository instructions and the requested files, commit range, or package. For a change review, inspect the diff against the supplied or verified base, include relevant staged, unstaged, and new files for local work, and read affected callers, contracts, and tests. For a project-wide review, follow the project's configured source and test paths. Respect tool exclusions and skip dependencies, caches, and generated files unless directly in scope.
- Identify the requested checks and their safe execution environment. In monorepos inspect shared configuration and package-specific overrides.
- Identify framework and package versions from manifests, lockfile and installed packages. Resolve material discrepancies before making version-specific recommendations.

## Deliver the report

Use the [shared report format](references/reporting.md) for all selected areas. Stop after delivering the initial report. The same approval boundary applies to production code, tests and tooling.

## After explicit approval

Map the follow-up to the reported IDs, categories or scope. If ambiguous, clarify before editing. Recheck current files and assumptions. Skip stale findings and report new issues separately. Keep changes minimal, preserve existing work and apply only the approved subset. Approval for formatting or behavior-preserving refactors excludes changes to behavior or public contracts.

Rerun affected checks and tests, compare with the initial results and inspect the final diff. Summarize changes by ID, remaining findings, failed or blocked checks and residual risks. A new review starts in report-only mode again.
