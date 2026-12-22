# Behavior and contracts

Trace success, denial, invalid input, absent data and partial failure from caller to observable outcome. For each change identify invariants and a way to verify them.

- Preserve business rules, validation, authorization, public signatures including parameter names, exceptions, HTTP status codes, response fields, ordering and null semantics.
- Check persisted values, write counts, transaction boundaries, event order, retry safety and external effects. Include backward compatibility with existing data and queued payloads.
- Verify precision, units, financial rounding, timezone and date boundaries. Check coercion at input boundaries. For example, PHP considers `'1' == 1` true and `'1' === 1` false. Trace consumer expectations before tightening comparisons.
- Inspect handling of sensitive data in output and logs, input validation and access checks for affected resources.

Compare old and target outcomes with the same input, dependencies and settings where possible. Check warnings promoted to exceptions, catch clauses that miss Error subclasses, returns in finally, resource cleanup, by-reference foreach variables reused after loops and state leaking between requests in long-lived workers. For JSON verify the encoded shape, missing versus null values and stable error codes. Note environment differences that could explain a changed result.

Separate intentional bug fixes from equivalent refactors. State the previous and expected outcomes, affected callers, migration needs and uncertainty. Prefer the smallest solution. Do not classify a change as safe solely because tests pass.
