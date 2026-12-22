# Static analysis integrity

**Static analysis.** Use configured PHPStan (with the project's Larastan extension and configuration when present), Psalm, or the project's other analyzers with their existing level, extensions, bootstrap, and baseline. Use the same analysis scope as CI when narrowing paths would hide affected callers or change configuration semantics. Identify tool crashes and version mismatches separately from valid diagnostics. If there is no configured analyzer, report automated static analysis as unavailable and continue the manual review of types and control flow.

## Verify tool coverage

Record the analyzer runtime separately from its configured target, parser, stubs and extension versions. Inspect included configuration and overrides in CI. A newer PHP executable does not upgrade a tool's parser or built-in signatures. When syntax is rejected, compare native lint on the intended interpreter before assigning blame. Document unsupported syntax and missed rules as coverage gaps. Preserve existing settings.

## Diagnose before proposing a fix

Distinguish actual defects, missing types, framework inference gaps, configuration errors and false positives. Compare base and current diagnostics with equivalent versions, scope and settings where possible. Track changes to exclusions and suppressions in the diff.

Never silence findings by lowering levels, broadening ignores, regenerating baselines, excluding files, adding inaccurate PHPDoc, widening to `mixed` or forcing an unsafe cast. Report a genuinely necessary suppression separately with evidence, narrowest scope and removal condition. A general approval to fix diagnostics does not authorize weakening checks.

## Type safety

Trace parameter, property and return types through callers and failure paths. Check missing or redundant nullable types, implicit coercion, loose comparisons, unnecessary `mixed`, exception contracts and PHPDoc drift. Check inheritance and public consumers before adding native types. For collections validate generic key and value types. For arrays derive shapes from every return path, distinguishing optional keys from nullable values. For example, suggest `array{id: int, name: string, price: int, available: bool}` only if all keys exist and price is an integer in the documented unit.

Check parameter contravariance, return covariance, nullable defaults and named callers across overrides. Distinguish uninitialized typed properties, null and missing keys. For collection outputs test list versus map shapes after filtering. For enum matches verify newly added cases and unknown stored values.

## Unused code

Look for unused imports, local variables and assignments, parameters, private properties and methods, unreachable branches, and apparently unused classes or functions in scope. Use any configured dead-code checks and verify their findings against the code. Check relevant registration and dynamic usage before flagging a symbol, including routes, service-container bindings, events and queued jobs, scheduled commands, reflection, and framework conventions. Preserve required interface, override, and callback signatures. A public API may have consumers outside the repository. Where usage cannot be established or ruled out, mark the item as a candidate and name the evidence needed to confirm it.

Include attributes, magic methods, named arguments and external entry points. An unused assignment can still execute required side effects. Preserve those effects when proposing removal.
