# PHP 8 release checks

Reviewed 2026-12-21 for PHP 8.0–8.6. Select boundaries using the [compatibility workflow](php-compatibility.md). These are high-value checks. For **each applicable release**, follow its linked migration guide and inspect all relevant sections, including new classes, functions, constants, changed signatures, incompatibilities, deprecations, removals, other changes, extensions, INI, SAPI and platform notes. Check the actual APIs and extension versions used by the project. Verify further releases against [official PHP releases](https://www.php.net/releases/) and their published migration guides before extending coverage. Never infer shipped behavior from an RFC alone.

Treat existing incompatibilities, future upgrade blockers, runtime deprecations, soft deprecations and optional improvements separately. Link findings to the affected release and exact source location. Record the concrete input that exposes a difference.

## [PHP 8.0](https://www.php.net/manual/en/migration80.php)

- **Candidates** — named arguments, attributes, constructor promotion, union types, mixed, match, nullsafe calls, WeakMap, Stringable and string search helpers. Check named parameter compatibility across overrides, reflection, unpacking and `call_user_func_array()` with associative keys.
- **Behavior** — compare numbers against non-numeric strings, including loose `in_array()` and switch cases. Test numeric strings, zero and whitespace. Match uses strict comparisons, has no fall-through and can throw UnhandledMatchError. Nullsafe access may skip side effects. Check internal TypeError and ValueError paths, incompatible inherited signatures and extension handles that became objects.
- **Legacy** — check required parameters after optional ones, including the historical nullable exception. Check class-name constructors, static calls to non-static methods and removed APIs such as `each()`. Test legacy error handlers and changed warning levels.

## [PHP 8.1](https://www.php.net/manual/en/migration81.php)

- **Candidates** — enums, readonly properties, intersections, never, first-class callables, Fibers, final constants, new expressions in initializers, string-key unpacking and `array_is_list()`. Check backed enum values in databases, serialization, callable scope and overwritten string keys.
- **Behavior** — test shared method-local statics in inherited methods, restrictions on `$GLOBALS`, named calls omitting earlier defaulted parameters before required ones, and MySQLi exception handling under the new default reporting mode.
- **Deprecations** — check null passed to non-nullable internal parameters in coercive mode, precision-losing float to int conversion including keys, tentative return types on internal interfaces, Serializable without modern serialization methods, direct trait static access and appending to false. Verify legacy payloads and callback contracts before changing types.

## [PHP 8.2](https://www.php.net/manual/en/migration82.php)

- **Candidates** — readonly classes, DNF types, standalone null, false and true types, trait constants, SensitiveParameter and `ini_parse_quantity()`. Verify inheritance, container hydration and whether sensitive data still appears in application logs.
- **Behavior** — check locale-independent ASCII case conversion and searches, date parsing with multiple signs, and exported class names. For non-ASCII data verify encoding and extension availability.
- **Deprecations** — check dynamic property creation, relative callables, legacy `${var}` interpolation and `utf8_encode()`/`utf8_decode()`. Distinguish stdClass, AllowDynamicProperties and magic accessors from actual property creation. A write inside `__set()` can itself create a dynamic property. Determine the original encoding before replacing conversion calls.

## [PHP 8.3](https://www.php.net/manual/en/migration83.php)

- **Candidates** — `#[Override]` on methods, typed class constants, dynamic class constant fetch, readonly reinitialization in `__clone()`, static variable initializers, `json_validate()`, `mb_str_pad()` and `str_increment()`/`str_decrement()`. Avoid parsing JSON twice when the decoded value is needed.
- **Behavior** — after inserting key -5 into an empty array, appending now uses -4 instead of 0. Test numeric keys and serialized output. Check trait static property storage when a child reuses a trait, constant visibility, date exceptions and negative decimals in `number_format()`.
- **Deprecations** — check `get_class()`/`get_parent_class()` without arguments, one-argument `ReflectionProperty::setValue()`, assertion configuration and increment/decrement edge cases. Distinguish soft deprecation of alphanumeric string increment from actual emitted diagnostics for specific inputs.

## [PHP 8.4](https://www.php.net/manual/en/migration84.php)

- **Candidates** — property hooks, asymmetric visibility, lazy objects, final properties, `#[Deprecated]`, `array_find()`, `array_find_key()`, `array_any()`, `array_all()`, `mb_trim()` and `bcround()`. Verify writes by reference, backing storage, hook recursion, ORM proxies and serializers. Test null matches, empty arrays and callback order.
- **Behavior** — check `exit()`/`die()` coercion and strict typing, recursive comparisons, indirect readonly mutation during cloning and extension handle changes. Test CSV escape settings explicitly against existing payloads and consumers.
- **Deprecations** — check implicitly nullable declarations such as `string $s = null`, reliance on the default CSV escape argument, `trigger_error()` with E_USER_ERROR, the E_STRICT constant and class name underscore. Review parameter order and parent contracts before making nullability explicit.

## [PHP 8.5](https://www.php.net/manual/en/migration85.php)

- **Candidates** — pipe operator, closures and first-class callables in constant expressions, `#[NoDiscard]`, explicit `(void)` discard, `#[Override]` on properties, asymmetric visibility for static properties, final promoted properties, `array_first()`, `array_last()` and the URI extension. Verify pipe callables accept the supplied value. Check empty arrays versus null values and pointer side effects when replacing `reset()`/`end()`. Review URI parsing and normalization against existing URL contracts.
- **Behavior** — check boolean comparisons with enums and other objects lacking comparison support, array/callable aliases and fatal error backtraces. Do not add `(void)` just to hide an ignored result.
- **Deprecations** — check null keys and array_key_exists(null, ...), non-canonical casts, backticks, semicolon case labels, non-numeric string increments and returning null from `__debugInfo()`. Treat `__sleep()`/`__wakeup()` as soft-deprecated and verify old serialized data before replacing them.

## [PHP 8.6](https://www.php.net/manual/en/migration86.php)

- **Language** — [partial function application](https://www.php.net/manual/en/migration86.new-features.php) binds arguments and returns a Closure. Check placeholder positions, variadics, named arguments, binding time and references. Distinguish the existing first-class callable syntax from a call with bound arguments. Check default values on readonly properties for later writes. Verify `#[Override]` on constants including enum cases, enum `__debugInfo()`, WeakMap reference assignments and mutations of objects held in constants.
- **APIs** — check [new functions](https://www.php.net/manual/en/migration86.new-functions.php) such as `clamp()` and stream error helpers for polyfill collisions. Test bounds, input types and error handling. Use [`Time\Duration` and polling types](https://www.php.net/manual/en/migration86.new-classes.php) only where relevant. Distinguish elapsed time from calendar arithmetic. Verify event loop integration and platform support.
- **Behavior** — [incompatibilities](https://www.php.net/manual/en/migration86.incompatible.php) include form feed in default trim characters, by-reference foreach after compaction, `array_intersect()` string conversion order, and magic property reads when `__isset()` materializes a value before `??` or `empty()`. Check invalid flags in `array_filter()`, `array_change_key_case()`, `pathinfo()` and `scandir()` for ValueError. Check NUL bytes, numeric bounds and extension-specific argument validation. Avoid assertions tied to exact JSON error strings.
- **Deprecations** — inspect [the full list](https://www.php.net/manual/en/migration86.deprecated.php). A return in finally can suppress an exception or replace a result. Removing it may change behavior. Distinguish returning a value or yielding in constructors/destructors from a bare return. Check nullable `__debugInfo()` return declarations separately from returning null in 8.5. Review restricted identifiers by declaration context, the third argument of `define()`, class strings passed when allow_string is false, objects passed to `array_walk()`, `array_walk_recursive()` or `http_build_query()`, legacy type aliases and locale-dependent sorting.
- **Environment** — check [other changes](https://www.php.net/manual/en/migration86.other-changes.php) relevant to configured extensions, persistent connections, worker exit handling and INI settings. Verify mixed worker versions during rollout.
