# Symfony testing

Use the [Symfony testing guide](https://symfony.com/doc/current/testing.html) for the installed version. Check the test kernel, environment overrides, service configuration, cache directory and any PHPUnit Bridge bootstrap or downloads before execution.

- Distinguish plain unit tests, container-backed `KernelTestCase` tests and HTTP requests through `WebTestCase`. Check that replaced services are the ones actually consumed and survive the intended request lifecycle.
- Trace route conversion, firewall, voter, validation groups and serialization. A simulated login can exercise authorization while leaving authentication untested. Verify redirects before following them when the destination matters.
- With Doctrine, inspect fixture purges and transaction wrappers. Flush and reload through a fresh persistence context where appropriate. An entity in the identity map can mask a missing database write. Verify relation ownership and cascade behavior.
- For Messenger distinguish routing to a test transport from handler execution. Check envelope contents, retries, failure transport and duplicate delivery where applicable. Verify transport reset between tests.
- For console work compare command-level results with application-level wiring. Check exit code, output, prompts and durable effects. Inspect kernel shutdown and restored service overrides when cases depend on order.
