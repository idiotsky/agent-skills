# Naming and C# style

- Use `nameof` for identifier references that should follow renames.
- Use the `Async` suffix for production methods that follow the Task-based Asynchronous Pattern unless existing contracts or framework conventions dictate otherwise.
- Private and protected fields, instance and static, use `m_camelCase`; constant fields use PascalCase; public and internal fields use PascalCase; local constants use camelCase. Preserve existing public contracts unless the task requires changing them.
- Make a new class `static` when it can be; otherwise make it `sealed` unless it is designed to be inherited. Do not change existing public classes this way without checking for inheritors and external consumers.
- Prefer method groups for lambdas that only forward a call when overload resolution, receiver evaluation and execution semantics remain unchanged. Invoke extension methods on their receiver.
- Use explicit `StringComparison` or `StringComparer` values when comparison semantics matter. Prefer ordinal comparisons for non-linguistic identifiers and culture-aware comparisons for user-facing text.
- Prefer property patterns and logical patterns (`and`, `or`, `not`) for multiple conditions on the same object when they improve readability and preserve behavior, including null handling. Group related checks in one property pattern where possible. Use direct access for a single Boolean flag.
- Keep `await` out of conditions: await on a separate line, store the result in a meaningfully named local, then evaluate the condition. Preserve short-circuit behavior by nesting the awaited call where needed.
- Build strings with `$""` interpolation: a variable or expression goes in a hole, never next to `+`. Arithmetic `+` is unaffected.

## Types and collections

- Use explicit local types, including built-in types. Use `var` only when the type cannot be named explicitly, such as an anonymous type.
- Write the type once. For non-collection types, use target-typed `new` where the declared language version supports it, as in `StringBuilder text = new();`. The same applies to elements of a collection whose declaration names the type, as in `IList<Sorter> sorters = [new("Name", SortDirection.Asc)];`.
- Collections use collection expressions: `List<string> names = [];`, `HashSet<string> seen = [with(StringComparer.Ordinal)];` for a constructor argument such as a comparer, `[a, b]` for elements, and `[.. query]` instead of a trailing `.ToList()` or `.ToArray()`. Use syntax supported by the declared language version. Preserve constructor arguments and semantics when a collection expression cannot express them.
- An empty dictionary is `Dictionary<string, int> counts = [];`; one with initial entries uses target-typed `new()` with a collection initializer, one `{ key, value }` pair per line. Use an index initializer such as `["Apple"] = 1` only when overwriting an existing value is intentional.
- Use collection expressions for collection values inside dictionary entries too.
