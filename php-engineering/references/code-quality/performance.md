# Performance and resource use

Estimate time and space growth against realistic input sizes. Trace nested loops, repeated work, object creation, string processing, unbounded collections, blocking operations, repeated file access, database queries and remote calls.

- Distinguish a proven repeated operation from a suspected bottleneck. Check frequency, cardinality, cache state and user-visible latency.
- Compare query counts as data grows. For index candidates check existing indexes, filter selectivity, sorting, available plans and write cost. Avoid executing expensive queries on live systems.
- Before proposing batching, caching or streaming, verify memory limits, ordering, consistency, invalidation and failure recovery.
- When safe, measure equivalent workloads on comparable runtimes and data. Record sample size, elapsed time, peak memory, query counts or external calls as relevant. Without measurements, describe expected complexity and a reproducible verification plan. Never invent percentage gains.
