# Persistence and external boundaries

## Database

- Compare test and target engines, versions, schema, constraints, collation, timezone and transaction settings. Identify the specific behavior a substitute may miss, such as a lock conflict or JSON comparison.
- Verify initial rows and query persisted state afresh. Check affected identities, counts, relationships, soft deletes and unchanged neighbors. An in-memory model can retain values that never reached storage.
- Trace failure after the first write. Verify rollback and external effects separately. A wrapping test transaction can conceal commit visibility, after-commit callbacks or a second connection's view.
- For a uniqueness race, use independent sessions coordinated at the critical read or write in an isolated environment. Verify final rows and both outcomes. Two sequential calls test repetition only.
- For migrations in scope, distinguish a fresh schema from upgrading representative existing data. Verify defaults, backfill, constraints and preservation of old rows. Exercise rollback only when supported and safe.

## Services and asynchronous work

- Check request method, destination, headers, payload and response mapping against a contract or representative fixture. Include malformed responses, timeouts, rate limits and permanent rejection where handled. Prevent unexpected live traffic.
- Separate enqueue, serialization, worker handling, acknowledgment and final effect. Trace redelivery after partial success. Verify deduplication by business identity and the final failed state when retries end.
- For storage, check actual bytes or metadata, path ownership and cleanup after failure. For caches, check cold and warm reads, tenant keys, invalidation and expiry. Never flush a shared store.
- For browser flows, confirm the browser, app and worker point to the same disposable environment. Wait for a visible outcome and capture sanitized failure evidence outside the checkout.
