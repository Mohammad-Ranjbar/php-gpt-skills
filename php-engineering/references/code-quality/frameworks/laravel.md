# Laravel review

Verify Laravel and Larastan versions, service providers, model conventions and active configuration. Use the [Laravel documentation](https://laravel.com/docs) for the project's major version.

## Eloquent and storage

- Trace relations through accessors, resources and views. Detect lazy loading, N+1, duplicate queries, queries in loops and unnecessary eager loading. Check query growth with multiple records.
- Check unnecessary columns while retaining primary and relation keys. For large get() results consider chunkById() or lazyById() only after verifying ordering, suitable keys, joins and concurrent updates.
- Review [index candidates](../performance.md), mass assignment, casts, global scopes, tenant boundaries and model events. Check transaction scope, rollback, race conditions, lost updates and duplicate writes.

## PHP version boundaries

Distinguish Eloquent attributes handled through magic methods from actual dynamic properties. Avoid adding public properties that bypass model accessors, casts, dirty tracking or relation loading. Before suggesting readonly, hooks or enums, check hydration, mass assignment, serialization and restoration of older queued payloads. For PHP 8.6 check custom `__isset()` implementations that materialize properties. Verify the actual path before reporting a change to `??` or `empty()`.

## HTTP and application services

Trace routes, middleware, policies, gates, validation and exception rendering. Check controller responsibilities, duplicated business rules, service boundaries and dependency injection. Consider FormRequest for repeated validation and API Resources for repeated representations. Verify authorization order, validation messages, status codes, wrapping and exposed fields before suggesting changes.

## Queues and cache

Check idempotency after partial success, retry policy, timeout versus queue redelivery and dispatch before commit. Verify serialized jobs with changed or deleted models. Check cache key isolation by tenant and user, invalidation after writes and rollback behavior.

Check bindings, observers, events, scheduled commands, Blade usage and implicit framework calls before flagging dead code.
