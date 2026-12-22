# PHP modernization

Start with the [support contract](php-compatibility.md). Use the [PHP 8 version guide](php-8.md) to identify compatible options and migration hazards. For earlier targets check the applicable [migration guides](https://www.php.net/manual/en/appendices.php), including PHP 7.4 typed property initialization and arrow function capture by value.

## Decide whether a change is useful

- Require a concrete benefit such as an enforced invariant, eliminated duplication or clearer failure path. Omit mechanical feature adoption. Keep improvements requiring a higher minimum in a separate upgrade section when relevant.
- Check introduction version, availability across all supported environments and any later semantic changes. Preserve framework conventions, named arguments, signatures, exception behavior, evaluation order, references, serialization and stored values.
- For example, constructor promotion may remove a redundant assignment in 8.0. Readonly from 8.1 restricts reassignment but permits mutation inside a referenced object. A promoted parameter default initializes through the constructor. An explicit readonly property default from 8.6 initializes the property before the constructor. Verify factories, cloning and hydration before suggesting either restriction.
- For loops replaced by array helpers verify early exits, callback arguments, keys, ordering, null and empty cases. For pipelines and partial applications verify invocation timing and captured arguments. Keep a clearer existing implementation when equivalence is uncertain.
- For new native types check inherited signatures and public consumers. For new attributes check whether the engine enforces the intended rule on every supported version. For new functions check extension availability, collisions and polyfills.

When Rector is configured, inspect rule sets, target version and paths. Use only verified dry-run behavior during review. Evaluate proposed transformations against [observable behavior](behavior-preservation.md). Report the affected PHP range, benefit, risk and a focused regression check. Never apply transformations before explicit post-report approval.
