# Coverage and CI evidence

## Read the denominator

Use an existing report only after checking revision, source paths, exclusions, suite, runtime, driver and collection mode. Identify omitted files, ignored code and missing CI shards. A stale report can guide investigation but cannot establish current coverage.

For requested measurement, check the installed driver and supported metrics against the matching manual, for example [PHPUnit 12.5 coverage](https://docs.phpunit.de/en/12.5/code-coverage.html). Verify the runner actually collected data and kept artifacts outside the project. If unavailable, state the blocker and provide a manual scenario assessment without estimating a percentage.

- Line coverage records executed lines. Branch coverage distinguishes decision outcomes. Path coverage tracks routes through control flow. None establishes that an assertion would detect an incorrect result.
- Example: an order update may execute on every run while every test checks only HTTP status. Inspect the stored quantity and rejected-update path even with high line coverage.
- Compare like-for-like reports. Keep changed-line coverage separate from whole-project coverage. Check merge completeness and overlapping files before interpreting combined jobs. Never average shard percentages.
- Apply only agreed project thresholds. Prioritize an unverified high-impact rule over an incidental uncovered getter.

## Additional evidence

Where mutation results exist, inspect the surviving change and matching assertions. Separate uncovered, equivalent, timed-out and genuinely undetected changes. Mutation runs can alter files and multiply execution cost. Use only requested, configured and isolated runs.

Check CI matrix coverage, skipped jobs, allowed failures, retries and whether a wrapper preserves runner exit status. Report which environments actually completed. A local pass covers only the observed runtime and selection.
