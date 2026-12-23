# Flaky tests and isolation

Start with the exact failing case, dataset, runtime, worker count, seed, order and first error. Preserve the original failure even if a retry passes. Compare revision, dependencies and environment before attributing a CI-only failure to a code change.

| Symptom | Controlled comparison when safe and in scope |
|---|---|
| Passes alone, fails in suite | Replay the order and narrow preceding tests. Inspect static state, globals, container bindings, listeners and environment restoration. |
| Fails around midnight | Pin the clock and timezone. Inspect expiration boundaries, daylight saving transitions and database precision. |
| Fails only in parallel | Compare serial and parallel execution. Check worker-specific database names, cache prefixes, queues, ports and paths. |
| Intermittent timeout | Trace readiness, locks, worker startup and completion signals. Check bounded waits and cleanup after exceptions. |
| Random constraint error | Capture the seed and generated identities. Check uniqueness assumptions, fixture collisions and stale records. |

Change one variable at a time. Use bounded reruns only where authorized by scope and safe. Record attempts and outcomes. Stop when the cause is isolated, the comparison no longer adds evidence or side effects become uncertain. Distinguish a real application race from a test sharing resources. A single green retry cannot establish a fix.

For slow suites, compare timings under similar conditions. Separate bootstrap, repeated migrations, fixture creation, I/O and application work. Preserve the boundary that gives the test value when recommending faster setup.
