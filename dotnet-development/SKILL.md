---
name: dotnet-development
description: Apply C# naming, formatting, implementation and test conventions and verify .NET changes on Windows and Linux when writing, modifying or reviewing .NET code and build configuration.
---

# .NET development

This skill does not authorize commits, publication, deployment, or repository-wide cleanup.

## Load guidance

Before any task or answer, including reviews, build configuration and small changes, read the following in parallel where possible:

- Always read `../development-standards/SKILL.md` and every reference matching its task table. Prefetch obvious matches alongside it from `../development-standards/references/`: `contracts.md` (renames, generated code, APIs, schemas, serialization, persisted data, messaging or other external contracts), `testing.md` (behavior changes, fixes, refactoring, tests or reviews thereof), `code-review.md` (reviews). Its table governs all matches.
- For writing, modifying or reviewing C# (including tests, tools and C# build scripts), read `references/csharp-style.md`.
- For any C# edit, code generation or review, also read `references/csharp-formatting.md`, unless a review excludes formatting.

Reassess when scope changes. Read each file once per task unless changed or lost from context.

Before editing, check the applicable `.editorconfig`, project files and imported build settings for target frameworks, C# language version and nullable context.

## Implementation and tests

- Include SQL references in rename checks and XML documentation in behavior updates.
- Preserve enumeration count and comparers when restyling asynchronous calls or collection conversions, including replacements of `.ToList()` or `.ToArray()` with collection expressions.
- Avoid repeated enumeration of `IEnumerable<T>` when enumeration is expensive, stateful or has side effects. Materialize once when appropriate, preserving any required deferred execution.
- Prefer direct implementations and composition. Introduce abstractions only for actual variation.
- Follow asynchronous I/O chains with `async`/`await`, propagate supported cancellation tokens, avoid `.Result`/`.Wait()` in those chains, and dispose owned resources with `using`/`await using` while respecting dependency lifetimes.
- Use the project's existing structured logging facilities.
- Parameterize queries and define transaction boundaries.
- Name test methods `MethodName_WhenCondition_ExpectedBehavior`. Use the exact name of the method under test, preserving its `Async` suffix when present. Use `Constructor` for constructor tests. A test being asynchronous does not itself require an `Async` suffix.
- Write the condition and expected behavior in PascalCase. Use verbs such as `Returns`, `Throws`, `Creates`, `Updates`, `Persists` and `Rejects`.
- With Moq, pass an expected collection directly in `Setup` and `Verify`, as in `Setup(e => e.LoadAsync(ids))`, not through `It.Is` with `SequenceEqual`; Moq compares collection arguments element by element, in order. Declare the collection as a local first, because an expression tree cannot contain a collection expression.

## Windows and Linux verification

- Use the actual project or solution paths and the repository's configured target frameworks. Check SDK, dependency and test prerequisites and run the configured analyzers. Verifying both operating systems does not require adding target frameworks.
- Affected cross-platform .NET projects must build and pass relevant tests on both Windows and Linux before work is considered verified.
- Only explicitly documented Windows-only projects or components are exempt from Linux build/runtime checks. Record the path, technical reason and applicable Windows checks in project documentation; an exception does not exempt unrelated projects or shared libraries.
- Use actual Linux execution or CI results for Linux acceptance; a Windows build with a Linux runtime identifier does not establish Linux test success.
- If a required platform is unavailable, report its checks as `Not Run` or `Blocked` following the shared verification and reporting rules.
