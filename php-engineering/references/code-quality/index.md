# Code Quality

Discover the project's active tooling from `composer.json` scripts and dependencies, `composer.lock`, CI jobs, tool config files, and project wrappers such as Makefile targets. Check each declared formatter and analyzer, including tools run through CI or containers, and verify how the project invokes them before running them. An installed dependency alone is weaker evidence than an active script or config. In a monorepo, check each in-scope package and any shared tooling it inherits. Read Docker or deployment definitions for runtime evidence.

Use the linked references for applicable checks. In a general quality review cover all relevant areas. Respect narrower requests. Run each applicable configured formatter and analyzer once per distinct configuration alongside manual review. A clean tool result cannot establish correct behavior.

1. Build the [PHP compatibility matrix](php-compatibility.md). Use the [PHP 8 release checks](php-8.md) for applicable versions, including intermediate upgrade steps. Keep [modernization](php-modernization.md) within the declared support contract.
2. Check [coding standards](coding-standards.md) and [static analysis, type safety and unused code](static-analysis.md). Keep existing levels, baselines and platform constraints intact.
3. Trace [behavior and contracts](behavior-preservation.md), [complexity and maintainability](code-smells.md), [dependencies, domain rules and failure handling](design-and-reliability.md) and [performance](performance.md). Include validation, authorization and failure paths.
4. Load [Laravel](frameworks/laravel.md) or [Symfony](frameworks/symfony.md) guidance only for relevant frameworks. For others verify local conventions and documentation for the installed version.
5. Review [test quality and run safe tests](../testing/index.md). Test affected callers and version boundaries, including inputs where old and new behavior differ.
6. Follow the [report format](../reporting.md). Assign stable finding IDs, explain risks and stop after reporting. Do not apply even trivial fixes.

