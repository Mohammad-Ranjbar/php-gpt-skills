# Review report

Report in the user's language. Lead with actionable regressions by severity. Keep unrelated existing debt brief. Merge duplicate evidence and retain stable IDs for later approval. If nothing actionable was found, state the actual scope and material coverage gaps.

## Findings

Use CQ-001 for Code Quality and TEST-001 for Testing, incrementing within each area. Keep one ID for a shared root cause.

Use a compact table or equivalent list. The following row is illustrative only.

| ID | Severity | Confidence | Category | Location | Impact |
|---|---|---|---|---|---|
| CQ-001 | High | Confirmed | Bug Fix | OrderService.php:84 | Missing order causes a method call on null |

For each finding give trigger, root cause, evidence (manual, tool or both), origin (regression, existing debt or unknown), concrete recommendation, risk and verification method. Name missing evidence for unused-code candidates. Require evidence before attributing a defect to the diff.

- **Severity** — Critical for serious security exposure, data loss or widespread outage. High for major failures or runtime incompatibility. Medium for bounded behavior, performance or maintenance costs. Low for small readability or structural issues. Info for optional improvements.
- **Confidence** — Confirmed for deterministic code evidence or reproduction. Likely for strong evidence with an unresolved assumption. Potential for a specific hypothesis with a verification path.
- **Category** — Formatting, Safe Refactor, Modernization, Compatibility, Deprecation, Bug Fix, Performance, Breaking Change, Test Coverage, Test Reliability or Needs Investigation. Flag breaking changes independently even when another category applies. Explain the affected contract and risk. Reserve Safe Refactor for supported behavior equivalence.

## Environment and checks

Record reviewed paths and revision, PHP support evidence, actual runtime per environment, framework and tool versions, and relevant settings for the selected checks. For Code Quality include formatter preset, analyzer level, baseline and exclusions.

For PHP compatibility or upgrade work, give one row per relevant target or group with identical evidence.

| Target and role | Actual runtime | Syntax | Platform | Analyzer coverage | Tests and diagnostics | Remaining gaps |
|---|---|---|---|---|---|---|
| 8.6 upgrade candidate (example only) | unavailable | blocked | blocked | parser support unverified | manual review only | verify on target |

For each version-sensitive finding state the first affected version, impacted supported branches, evidence and compatible remedy. Link the relevant official section for migration claims. Distinguish current failures, upcoming upgrade blockers, runtime notices, soft deprecations and optional improvements. Assess severity by actual impact, including whether CI promotes diagnostics to failures.

For each check include tool, command or manual method, scope, result and limitations. For a full quality review include each detected formatter and analyzer even when unavailable. Distinguish passed, failed with findings, blocked (including crashes) and skipped with reason. Identify mock coverage and missing target runtimes. Do not sum overlapping tool counts.

For Testing, include the runner and configuration, suite or filter, matched and executed counts when known, skips, failures, errors and relevant diagnostics. Flag zero matches and incomplete runs. For each material gap, connect the behavior to the existing test or searched scope, missing observation and smallest proposed case. Label measured coverage with its metric and source scope. Keep manual assessments and proposed tests separate from run results.

End the initial report without editing. When fixes are proposed, invite explicit approval by ID, category or clearly defined scope. Keep follow-up changes within that approval.
