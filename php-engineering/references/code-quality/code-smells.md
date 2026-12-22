# Complexity and maintainability

For a general quality review consider all 13 checks in scope. For a targeted request follow the relevant checks and trace affected callers. Use the project's configured rules and thresholds. Do not invent limits for lines, nesting, dependencies, parameters or scores.

Use configured PHPMD, PhpMetrics, PHPCPD, PHP Insights or equivalent checks where available. For SonarQube use authorized existing results matching the revision and scope. Avoid uploading source. Record the metric, tool, configuration, measured unit and threshold when available. Distinguish measured scores from manual observations. If tools are missing, review the code paths directly.

## Control flow

### Cyclomatic Complexity

Trace independent control-flow paths through branches, loops and exception handlers. Identify a specific decision that lacks coverage or makes a rule difficult to change. Check the tool's counting rules before comparing scores. Independent paths do not enumerate all input combinations or determine the exact test count. Suggest a decision table or isolate a cohesive rule when this improves verification.

### Cognitive Complexity

Identify where the reader must reconstruct enclosing conditions, alternating boolean operators or non-linear control flow. Explain the state that must be remembered. Prefer a named predicate or clearer sequence if short-circuiting, side effects and exception order survive. Never infer a cognitive score from branch count.

### Deep Nesting

Trace the deepest relevant chain and the work that follows each block. Check whether early exits or loop guards preserve cleanup, outer-loop processing and the normal return value. Changing indentation alone does not reduce the number of decisions.

## Scope and contracts

### Long Methods

Identify separable phases, shared mutable locals and distant dependencies between reads and writes. Extract a phase with clear inputs and outputs when independently testable. Preserve transaction boundaries, error handling and order. A linear, readable workflow can stay intact.

### God Classes

Look for a class controlling multiple independent policies, mutable state and unrelated collaborator groups. Map each group to callers and reasons for change. Suggest moving one cohesive policy behind the existing API. A large facade or dependency count alone is insufficient.

### Excessive Parameters

Inspect callers for swapped same-type arguments, placeholder nulls and invalid combinations. Group values only when they share meaning and invariants. Check named arguments, callbacks, overrides and public consumers. Avoid replacing an explicit signature with an untyped options array.

### Boolean Flag Arguments

Trace both values and combinations at real call sites. Distinguish an input fact from a flag selecting different operations. Use named arguments to clarify a stable PHP 8 API, separate entry points for distinct operations, or a supported enum for mutually exclusive modes. Preserve defaults and existing callers.

### Mixed Responsibilities

Identify different reasons for change within one method, class or module, such as pricing rules coupled to HTML rendering. Show which changes or tests interfere. Separate the policy from the effect or representation. Keep orchestration that delegates independent tasks without owning their rules.

## Reuse, reachability and meaning

### Duplicate Code

Cite both locations and compare domain rules, units, rounding, exceptions and update history. Extract one shared rule only if both sites must evolve together. Similar code for independent policies can legitimately diverge. Include a test for each consumer.

### Dead Code

Distinguish unreachable branches, overwritten values and apparently unused symbols. Prove reachability from actual entry points and check [dynamic usage](static-analysis.md) before claiming removal is safe. An unused result may still trigger I/O or exceptions. Keep uncertain public or framework entry points as candidates with a verification step.

### Magic Numbers

Locate unexplained domain values, units, protocol codes and repeated thresholds. Resolve meaning from schema, tests, configuration or contracts before naming a constant, enum or setting. Verify boundaries and avoid merging equal values with different meanings. Skip self-evident arithmetic and conventional counters.

## Design cost

### Unnecessary Abstraction

Follow a caller through a wrapper, interface or factory. Identify what contract, adapter, testing seam or isolation it provides. Suggest inlining only when a concrete indirection cost outweighs its role. Check bindings, decoration and external consumers. One implementation alone is insufficient evidence.

### Overengineering

Compare the current requirement with the full solution, including configuration, speculative extension points, deployment and failure paths. Name the concrete cost and the smallest simpler design satisfying today's constraints. Verify audit, reliability and extension requirements before recommending removal.

## Report decisions

For each actionable finding name the signal, location, evidence, maintenance impact, smallest [behavior-preserving option](behavior-preservation.md) and verification case. Merge overlapping signals under one finding ID when they share a cause and remedy. Report a violated configured rule separately from any unproven behavioral impact. Avoid imposing SOLID, DRY, repository layers, strict_types or readonly mechanically. Respect the parent skill's report-only first phase.

Metric references include [PHPMD code size rules](https://phpmd.org/rules/codesize.html) and [SonarSource Cognitive Complexity](https://www.sonarsource.com/docs/CognitiveComplexity.pdf).
