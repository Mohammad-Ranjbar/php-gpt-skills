# Behavior and test levels

Start from an explicit contract, accepted example, caller or prior behavior. Identify conflicting evidence and ask for a decision if the expected result is genuinely unclear. Avoid deriving every expected value from the implementation under review.

For each material risk, record the starting state, action, observable result, forbidden side effects and existing test location. Search related suites, shared helpers and datasets before declaring a gap. Mark whether the case is asserted, merely exercised, simulated, missing in the inspected scope or unverified.

| Contract | Cases worth separating | Evidence to seek |
|---|---|---|
| Input and conversion | absent key, explicit null, empty string, zero, numeric string, false | accepted type, normalized value or specific validation error |
| Limits and rounding | just below, equal, just above, currency precision, expiration instant | exact amount or state at the boundary |
| Access | guest, permitted user, wrong owner, different tenant | intended denial, no leaked fields or writes |
| State transition | valid, invalid, repeated, stale version | durable state, event count, unchanged unrelated records |
| Dependency failure | timeout before or after acceptance, partial response, retry exhaustion | recovery path, duplicate prevention, observable error |

Choose the lowest level capable of detecting the failure. Use a unit test for a calculation, integration for SQL constraints or adapter mapping, HTTP for middleware and serialization, and a browser for behavior dependent on client interaction. Reserve end-to-end checks for critical handoffs. Judge the actual dependencies exercised regardless of suite name.

Example: for a discount starting at 100, a test at 120 cannot distinguish `>=` from `>`. At exactly 100 assert the expected discount. Include a below-threshold case to catch an unconditional discount.
