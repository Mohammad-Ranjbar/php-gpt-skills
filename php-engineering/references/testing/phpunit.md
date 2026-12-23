# PHPUnit

Use the installed major's manual and local configuration. The [PHPUnit 12.5 runner manual](https://docs.phpunit.de/en/12.5/textui.html) illustrates selection and outcomes. Verify supported options before using them.

- Resolve the active XML file, including explicit configuration, local overrides of the distributed file, suite membership, bootstrap, extensions and environment variables. Compare the CI invocation with local defaults.
- After isolation checks, prefer the existing project command. For a direct runner, a selection such as `vendor/bin/phpunit tests/Unit/PriceTest.php --filter testRoundsTax` is illustrative. Confirm matched names and datasets. A substring may select more than one method.
- Check naming conventions, attributes or annotations against the installed version. Trace inherited setup, teardown, dependencies and data providers. Look for setup skipped by an override or provider data relying on per-test initialization.
- Inspect expected exceptions immediately before the intended operation. An earlier failing fixture can satisfy a broad expectation. Assertions after a thrown exception cannot verify rollback.
- Separate failed assertions and errors from risky, incomplete and skipped tests. Check how warnings, notices and deprecations affect this project's CI exit policy. A test with a verified mock expectation may have meaningful checks without a direct assertion.
