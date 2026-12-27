# C# formatting

- Code between `// @formatter:off` and `// @formatter:on` is deliberately laid out: do not wrap, reflow or otherwise reformat it, even past 120 characters.
- Keep C# lines, including XML comments and string literals, within 120 characters.
- For code touched by the change, collapse unnecessary line breaks when the resulting line fits within 120 characters and follows the shared formatting rules. Preserve line breaks required by those rules or needed for readability; keep unrelated formatting out of scope.
- Preserve semantics and significant whitespace. Specific layouts override general wrapping and collapsing, not the 120-character limit.

## Assignments and calls

- When a declaration or assignment is too long, keep the start of the right-hand side on the `=` line and wrap inside it. Indent continuation lines by four spaces. Break after `=` only when the left-hand side leaves no room or when the rules for string concatenation, initializers, raw strings or collection expressions require it.
- Keep method calls on one line when they fit within 120 characters. For a single argument, break before `(` for a lambda expression and after `(` otherwise. For multiple arguments, prefer breaking after commas. Break after `(` if the first argument does not fit. Indent continuation lines by four spaces and wrap individual arguments further as needed.

Wrapped sole lambda:

```csharp
InvalidOperationException exception = await Assert.ThrowsAsync<InvalidOperationException>
    (() => service.SaveAsync(validatedRequest, cancellationToken));
```

## Initializers

- An object initializer goes on one line when the whole object creation fits on the line where it starts; do not break after `=` only to make it fit. Otherwise every member goes on its own line, never two on one line.
- When entries are on their own lines, end the last entry of an object, collection or array initializer, collection expression, `enum` or `switch` expression with a comma, like every other entry. Omit the trailing comma in single-line forms; C# does not allow one in argument or parameter lists.
- For multi-line initializers in assignments and declarations, keep `new()` on the `=` line with braces under `new`. Move `new()` to the next line indented four spaces only if alignment would exceed 120 characters or wrap an otherwise single-line member. Keep those members on one line and braces under `new`.
- Rider exception: when `new()` (or an explicit constructor required for chaining) occupies its own line and chained calls start on separate lines after `}`, indent the entire initializer and chain four more spaces. A same-line call like `}.Build();` does not change alignment.

```csharp
// Excerpt after a long assignment target and =
    new FixtureBuilder()
        {
            AssemblyName = "Contoso.Application.Services",
            PublicKeyToken = "b77a5c561934e089",
            TargetFramework = "netstandard2.0",
        }
        .Add(item)
        .Write();
```

- As an argument, start an object creation with a multi-line initializer on its own line four spaces beyond the call. Align braces under `new`, entries four spaces deeper. Never align under an inline `new` after other arguments.

```csharp
.Add("lib/net48",
    new FixtureAssembly
    {
        AssemblyName = "Contoso.Application.Services",
        PublicKeyToken = "b77a5c561934e089",
        TargetFramework = "netstandard2.0",
    })
```

## Collections and strings

- When a collection expression does not fit on the `=` or `=>` line, put it on the next line, indented four spaces, if it fits there. Otherwise put `[` and `]` on their own lines at the declaration's indent, with one element or `..` spread per line, indented four spaces.
- A collection value inside an entry is a collection expression too: `{ "AUS Eastern Standard Time", ["Australia/Sydney", "Australia/Melbourne"] },` on one line when it fits; otherwise put `{`, the key, the value and `}` on their own lines, and when the value itself does not fit, put `[` and `]` on their own lines with one element per line.
- For a multi-line raw string in a declaration or assignment, put the opening `"""` on the next line, indented four spaces. Align the content and closing `"""` with the opening delimiter, preserving significant whitespace.
- Split long strings into literal or interpolated operands only, with trailing `+`. Align continuations under the first operand (Rider binary expression alignment). If that exceeds 120 characters, break after `=` and put each operand on its own line indented four spaces.

## Comments

- For `// WARNING:` and `// NOTE:` comments, indent continuation text four spaces after `//`. Separate distinct comment blocks with a bare `//` line.
