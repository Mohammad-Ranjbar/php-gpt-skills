# Assertions, fixtures and test doubles

## Would a plausible defect fail this test?

Mentally remove the write, swap the owner, return an empty collection or dispatch twice. Identify the exact assertion that would fail. Where none would, describe the surviving defect and minimal additional observation.

- Match comparison semantics to the contract. Check strict types for identifiers and booleans, decimal precision for money, justified tolerances for approximate values and order only when guaranteed. A set comparison can hide duplicates.
- Inspect collection size and identity before assertions inside loops. Check that negative tests reach the intended rule with otherwise valid input. A generic error status can hide an unrelated failure.
- Trace fixture defaults, factory callbacks, shared builders and setup side effects. Establish a distinct initial state. A record created in setup may satisfy an existence assertion even if the operation does nothing.
- Keep expected values independent of the production calculation. Prefer named examples that expose the rule. Inspect snapshots for meaningful fields, hidden omissions and incidental timestamps.
- Assess maintainability by impact. Flag opaque helpers, unrelated scenarios or repeated setup when they conceal the failure cause or make contract changes error-prone. Assertion count alone is weak evidence.

## Select the right boundary

Use stubs for controlled responses, spies or mocks for required interactions and fakes for stateful substitutes. Check payload, recipient, frequency and ordering only where contractual. Avoid mocking the behavior being evaluated or requiring private call sequences.

For a payment timeout, verify the recorded pending state and stable retry identifier. A gateway mock can demonstrate the submitted request. Adapter serialization and provider acceptance need separate evidence. Identify any real boundary left untested.
