# Laravel testing

Match the installed Laravel version and test base class. Inspect the project's PHPUnit or Pest bindings, application bootstrap, environment overrides and cached configuration. Consult the corresponding framework guide, for example [Laravel 12 database testing](https://laravel.com/docs/12.x/database-testing).

- Trace `RefreshDatabase`, migrations, transactions, seeders and parallel database creation before running. Verify every connection and worker target. Check factory events and observers for unintended jobs or external writes.
- For HTTP tests verify route binding, middleware, guard, policy and FormRequest behavior. Compare guest, wrong owner and authorized requests with otherwise valid data. Check validation keys, JSON structure, sensitive field omissions and redirected session errors as appropriate.
- Investigate bypasses such as disabled middleware or a mocked policy when the claim concerns access control. A direct controller call skips the request pipeline.
- Reload Eloquent state and check the intended connection, casts, scopes, pivot records and soft deletes. Verify unchanged rows on denial. For after-commit dispatch, check whether the test ever reaches the relevant commit.
- Review when event, queue, bus, notification, HTTP and storage fakes are installed. Faking an event may suppress a listener under test. Check recipient, payload and duplicate dispatch. Exercise the job or listener separately when its effect matters.
- For scheduled tasks or console commands check exit status, output, partial writes and repeat execution. Restore simulated time and facade state between cases.

Example: a denied order edit should produce the project's denial response, preserve the original quantity and enqueue no update job. A successful dispatch assertion in a different test leaves worker processing unverified.
