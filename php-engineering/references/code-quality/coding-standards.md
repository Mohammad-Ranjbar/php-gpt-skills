# Formatting and coding standards

**Formatting.** Evaluate against the project's documented or configured rules. Use its check command or the installed formatter's equivalent, such as `pint --test`, `phpcs`, or `php-cs-fixer fix --dry-run --diff`. If the project has no defined style, use PHP-FIG PER Coding Style as a manual reference for constructs available on the supported PHP versions. An available PSR-12-only check is a partial check, so report which standard and preset actually ran. Keep style findings separate from behavior defects.

Inspect wrapper scripts before use. Verify the installed tool's check flags, cache behavior, selected files and preset. Avoid fixer mode even when the project script is named lint. If only a writing script exists, use an equivalent verified check or report the gap. Check parser support for newer constructs before attributing a failure to style. Separate risky transformations that change types, comparisons, visibility, imports or call behavior from whitespace fixes. Keep approved formatting scoped to the selected files and inspect the resulting diff for unrelated edits.

- Coding style: [PHP-FIG PER Coding Style](https://www.php-fig.org/per/coding-style/) and [PSR-12](https://www.php-fig.org/psr/psr-12/).
