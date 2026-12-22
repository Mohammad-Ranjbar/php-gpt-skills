# PHP compatibility review

## Establish the contract per package

- Record the exact Composer `require.php` expression, exclusions, applicable conflicts, extension requirements and documented support policy. Keep disjoint branches and patch cutoffs intact. A lockfile is evidence for one dependency resolution. Record `config.platform.php` and any emulated extensions separately.
- Compare analyzer targets, CI jobs, deployment images and actual CLI, web and worker runtimes where known. Check the final image, not just the build stage. A CI job for a formatter may require a newer PHP than the application. Label inferences. If a conflict changes the verdict, ask which policy governs while continuing independent checks.
- Separate **supported now**, **observed in use** and **proposed upgrade**. Check [upstream support](https://www.php.net/supported-versions.php) at review time. Report lifecycle risk separately. Never drop a promised branch or raise a minimum because of end of life, a newer CLI or an available feature.

## Build the review matrix

1. Identify the lowest allowed patch in each branch, every released minor in scope and exact deployed patches. For example, `^8.1` admits 8.1 through 8.6 among the releases covered here. `~8.1.0 || ~8.4.0` excludes 8.2 and 8.3. An open range cannot prove support on future versions.
2. Use the [PHP 8 migration checklist](php-8.md) for each applicable boundary. For an upgrade from 8.1 to 8.6, inspect changes in 8.2, 8.3, 8.4, 8.5 and 8.6 even if deployments skip releases. Test only in-scope targets. Check older and newer release guides when outside this matrix.
3. For new code, check syntax, class loading, functions, constants, signatures, attributes, extensions and behavior against every supported path. A feature introduced before the minimum may still have changed later. Verify patch-specific fixes with the [PHP 8 changelog](https://www.php.net/ChangeLog-8.php).
4. A runtime guard cannot protect unparseable syntax in the same file. For a separate version-specific implementation verify autoloading, discovery, preloading and fallback tests. For polyfills verify installed version, bootstrap order, extension behavior, signature and collisions with new built-ins. A recognized attribute name alone does not prove engine enforcement.
5. Trace platform-sensitive paths such as integer width, timezone, locale, INI defaults, optional extensions and resource-to-object changes. Check cached payloads, persisted jobs and old/new workers during rolling deploys when applicable.

## Collect evidence without changing the project

- Prefer configured CI or container environments. For each available target record actual `php -v`, SAPI, relevant `php -m` and `php --ini` in the same execution context. Avoid exposing secrets. Never replace project settings with a bare CLI for an application verdict.
- Run the project's safe lint or `php -d error_reporting=-1 -l path/to/file.php` for each relevant file under applicable interpreters. Inspect diagnostics even on exit zero. Lint cannot prove method contracts across files, runtime API availability or behavior.
- Use configured PHPCompatibility for the actual target branches where supported. Check the installed ruleset's coverage. A version range across a gap can give misleading results. Identify unsupported branches and verify manually.
- When relevant run `composer check-platform-reqs` for the installed set or `composer check-platform-reqs --lock` for the locked set on the actual target. Distinguish development and production dependency sets. Never bypass requirements, rewrite the lock or install a new dependency set in the reviewed project.
- Run [affected tests](../testing/index.md) on available safe targets. Capture compile and runtime deprecations, including diagnostics hidden or converted to exceptions by the runner. Separate application, dependency and tool findings. If the runner cannot boot, report the failing layer and continue independent checks.

For each target report exact runtime or unavailable, lint, platform, analyzer coverage, relevant tests, deprecations and gaps. Separate manual evidence from execution. Group identical outcomes while retaining version differences. Avoid claiming full support from a newer runtime, emulated platform, passing analyzer or one tested patch.

See [Composer versions](https://getcomposer.org/doc/articles/versions.md), [platform configuration](https://getcomposer.org/doc/06-config.md#platform), [platform checks](https://getcomposer.org/doc/03-cli.md#check-platform-reqs), [PHPStan targets](https://phpstan.org/config-reference#phpversion) and [PHPCompatibility](https://github.com/PHPCompatibility/PHPCompatibility#using-phpcompatibility).
