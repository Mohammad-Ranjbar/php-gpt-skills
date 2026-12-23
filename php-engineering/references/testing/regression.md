# Regression and characterization tests

During review, describe a proposed test in terms of setup, action, expected observation and why the current suite would miss the defect. Mark it as proposed. Keep the report separate from implementation.

After explicit follow-up approval covering the relevant edits, recheck the finding and use the project's existing test style.

- **Bug fix** — Reproduce with the smallest valid fixture on the affected version. Confirm failure for the intended assertion. Apply only authorized changes and rerun the same case. If the earlier version is unavailable, state that the failure was inferred. For test-only approval, report any remaining failure without editing production code.
- **Refactor** — Capture externally visible results and effects before the change. Compare equivalent fixtures on both versions, controlling only incidental variability. Flag disputed behavior before freezing it as a contract.
- **Intentional contract change** — Identify consumers and explicit new expectations. Preserve unaffected behavior. Explain each changed assertion or snapshot. Never weaken a check just to produce a pass.
- **Flaky test fix** — Replay the original conditions and controlled comparison. Report observed pass counts and remaining uncertainty.

Run affected neighboring cases within scope, compare against baseline failures and inspect the final diff. Separate newly added tests, existing tests, simulated dependencies and unexecuted proposals in the follow-up report.
