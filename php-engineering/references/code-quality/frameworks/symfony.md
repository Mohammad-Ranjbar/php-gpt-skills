# Symfony review

Confirm installed component versions and environment-specific configuration. Use the matching [Symfony documentation](https://symfony.com/doc/) and skip absent components.

- Trace routes, controller arguments, validation groups, voters, access rules, exception mapping and serializer groups. Verify response fields and HTTP status codes.
- Check service aliases, autowiring, tags, attributes, event subscribers, console commands and Messenger handlers before classifying symbols as unused.
- When Doctrine is present, review lazy loads, query counts, flush boundaries, cascades, transaction rollback and memory retained during batch work.
- For Messenger, inspect middleware order, retries, duplicate delivery and consistency between dispatch and persistence. Check cache invalidation and user isolation.
- Inspect console boot and cache writes before commands. Keep review output outside the project.
