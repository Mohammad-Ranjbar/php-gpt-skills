# Dependencies, domain rules and failure handling

For a general review apply the relevant checks below to affected callers, state changes and failure paths. For focused work use only the applicable group. Follow the parent skill's report-only boundary. Treat a design signal as a finding only when supported by an affected path, a project rule or a concrete change scenario.

## Dependencies and change impact

### High Coupling

Trace a business rule to details owned by another component, such as an ORM layout or a provider-specific response. Show how an unrelated representation change reaches consumers. Normalize at an existing boundary when that reduces propagation. A direct call through a stable contract is often sufficient.

### Circular Dependencies

Show a complete directed path back to the starting point, including container bindings, listeners and callbacks where relevant. Distinguish import cycles, construction failures and reentrant execution. Verify eager versus lazy resolution and termination guards before claiming recursion. Suggest moving the shared rule or assigning one coordinator. Verify construction and invocation counts.

### Feature Envy

Find decisions that repeatedly inspect a different object's internals while ignoring their own state. Check whether ownership of the invariant belongs with that object. An explicit policy, mapper or cross-aggregate calculation can legitimately use several objects. Preserve lazy-loading behavior and avoid adding persistence to a pure rule.

### Shotgun Surgery

Identify one policy change that requires coordinated edits across independent files. Cite the sites and a missed update or concrete risk of divergence. Distinguish deliberate boundaries such as versioned contracts, migrations and consumer tests. Centralize only the shared decision and test each affected consumer.

## Data and sequencing

### Primitive Obsession

Trace interchangeable scalars such as customer and order IDs, timestamps, currencies or quantities with different units. Demonstrate a plausible mix-up or repeated validation. Prefer explicit names, conversion at a boundary or a small validated type when it enforces a real invariant. Preserve storage and wire formats.

### Invalid States

Derive valid combinations and transitions from user requirements, tests, schema and existing contracts. Find a reachable writer that can bypass an invariant. Check hydration, partial updates and concurrent writers. If the rule is uncertain, report the missing evidence. A new constraint or rejected input changes behavior and may need a data migration.

### Temporal Coupling

Check whether a valid-looking call silently depends on a previous call. Exercise a missing, repeated or reordered step and reuse of an instance. Consider construction with required state, an atomic operation or an explicit lifecycle. Legitimate ordered protocols should fail clearly on invalid transitions.

## Execution and failure paths

### Hidden Dependencies

Trace reads of ambient state such as a global, authenticated user, clock, environment or container lookup. Show how identical explicit inputs yield different results across jobs or tests. Prefer passing the required value at an existing boundary. A framework entry point can appropriately read context.

### Unexpected Side Effects

Check reads, getters, serialization and validation for hidden writes, network calls, dispatch, input mutation or destructive iteration. Trace repeated evaluation and retries. Preserve intentional effects, timing and ordering. Removing an effect relied on by callers requires separate approval for that behavior change.

### Swallowed Exceptions

Trace catch blocks, ignored failures and success responses through the caller and retry policy. Test a known absence separately from an unexpected failure. Respect deliberate best-effort behavior. When translating errors preserve the cause, avoid exposing sensitive details and check whether propagation could duplicate an effect. Do not add logging or retries indiscriminately.

## Prioritize evidence

For competing maintainability findings, weigh affected consumers, observed failures and frequency of relevant edits. When useful and available, inspect scoped history with `git log --no-merges -- path/to/file.php` and verify actual patches. Exclude bulk formatting, generated changes and renames from churn conclusions. Lack of history is an evidence gap. Frequency alone cannot establish a defect.

For each actionable issue show the shortest reproducing sequence or change, file and line, observed or plausible impact, smallest remedy and verification case. Distinguish current bugs from design risks. Merge shared causes with [code smell findings](code-smells.md) and apply [behavior preservation](behavior-preservation.md). Compare before and after under equivalent settings only after approval.
