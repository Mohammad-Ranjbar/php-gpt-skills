# Pest

Check the installed Pest, plugins and underlying PHPUnit versions. Consult the matching [Pest filtering guide](https://pestphp.com/docs/filtering-tests) and project scripts.

- Trace directory bindings in `tests/Pest.php`, base test classes, traits, global helpers and nested hooks. Verify which directories actually boot the framework and reset state.
- Inspect focused tests, conditional skips, todos, groups, exclusions and CI partitions. After isolation checks, a selection such as `vendor/bin/pest tests/Feature/OrdersTest.php --filter "rejects expired orders"` may fit a direct runner. Verify the full displayed description and matched datasets.
- Expand shared datasets and nested descriptions into concrete cases. Check when bound values are created relative to database setup. Look for reused mutable objects, accidental combinations and missing boundary rows.
- Read custom expectations and higher-order chains through to the compared value. Check that each case exercises its intended input and verifies the result. Inspect snapshot contents and volatile fields before recommending an update.
- When parallel runs differ, compare hooks, worker resources and order with a serial run where allowed. Keep architecture checks separate from evidence of runtime behavior.
