# Test selection and safe execution

## Resolve the command

- Identify the package root, working directory, installed binary, PHP CLI, extensions, runner version and active configuration. Compare Composer scripts and lockfile with CI jobs, containers, Make targets and local overrides. Read nested scripts before invoking a wrapper.
- Trace suite directories, suffixes, excluded paths, groups, environment conditions and CI shards. Check that the selected file, method or dataset is discoverable. Verify that wrappers forward arguments to the intended command.
- For a focused review start with affected tests. Expand to consumers and the relevant suite for a shared contract, or all in-scope suites for a whole-project review. Honor explicit limits even when a wider run would help. Explain remaining gaps.

## Before invoking project code

Treat discovery, help commands and coverage collection as possible code execution. Inspect autoload files, plugins, extensions, bootstrap, hooks, base classes, providers and teardown. Check for automatic dependency downloads, generated files and scripts that also fix code.

- Resolve effective connections, including environment overrides, cached settings, secondary databases, queues and storage. A testing environment name alone proves no isolation. Keep real credentials out of the process and redact sensitive output.
- Verify that resets, migrations, truncation, cleanup and outbound requests can affect only disposable resources. Use isolated substitutes or dedicated test services. Keep untrusted runs sandboxed with external access restricted.
- Check result caches, coverage, snapshots, logs, framework caches and temporary files. Use supported non-writing options or redirect output outside the checkout. If needed, use an isolated disposable copy preserving the reviewed changes. Never regenerate snapshots or install missing tools during review.
- If isolation fails, block only the affected run. Record the unresolved dependency and continue independent safe checks. Never retry a destructive bootstrap against an uncertain target.

## Interpret the run

Capture the effective command, selection, runtime, exit status, counts and first actionable failure. Reconcile results with intended cases. Zero matches leave the behavior unverified. Separate assertion failures, unexpected application exceptions, bootstrap errors, timeouts and runner crashes. Report partial runs, fail-fast limits and diagnostics even when the exit code is zero. Compare working tree state with the initial snapshot and preserve user work.
