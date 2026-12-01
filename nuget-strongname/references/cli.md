# CLI acquisition and commands

## Resolve and acquire the tool

At task start, use an explicit user or repository tool version when supplied. Otherwise query the current latest stable GitHub Release of `idiotsky/NuGetStrongName`, excluding drafts and prereleases. Record the resolved version and retain it for every invocation in this task; resolve afresh for the next task. If version discovery fails, report the prerequisite instead of silently treating a cached installation as latest.

Reuse a repository-configured installation only when its top-level `--version` matches the resolved version. Otherwise acquire that exact version from an approved package feed or GitHub Release `v<version>`, containing `NuGetStrongName.Tool.<version>.nupkg` and `SHA256SUMS`. Confirm the release and assets exist instead of assuming that a source version has been published. Verify the downloaded nupkg SHA-256 against the manifest before installation.

Install the verified nupkg from a local staging feed into a task-local tool directory using `dotnet tool install --tool-path <tool-directory> NuGetStrongName.Tool --version <resolved-version> --add-source <staging-feed>`. Check the installed executable's top-level `--version` against the resolved version. Use an isolated NuGet configuration for installation if the caller's source mapping excludes the tool. Keep package acquisition for the upgrade itself in the caller's repository configuration. Do not weaken its source mapping to install the tool.

The tool needs a .NET 10 or .NET 11 SDK for installation and the matching runtime for the selected tool TFM. The .NET 11 SDK selects the net11.0 payload even when runtime 10 is also installed; it needs runtime 11. Use an SDK root containing the intended SDK/runtime when isolation matters. Inspect `global.json` before choosing the installation working directory. Windows and Linux are supported without `sn.exe` or PowerShell.

If no verified release/package is available, report the prerequisite and allow the caller to supply an approved nupkg of an explicitly selected version. Do not replace the release with an arbitrary checkout, a consumer's legacy signing program, or a newly written signing implementation. The skill requires no fixed development checkout path and contains no tool binary or key.

## Commands

The examples use argument placeholders; substitute actual values and quote paths for the current shell. Invoke the installed `nuget-strongname` executable by its full path when it is not on PATH.

Inspect without a key or output:

```text
nuget-strongname sign-package --package-id <upstream-id> --version <upstream-version> --repository <consumer-repository>
```

Sign when inspection requires it:

```text
nuget-strongname sign-package --package-id <upstream-id> --version <upstream-version> --repository <consumer-repository> --key-file <consumer-key.snk> --output <signed-feed> --output-version <distinct-signed-version>
```

Use `--input <upstream.nupkg>` instead of the `--package-id`/`--version` pair for an already acquired package. Retain `--repository` for the caller context. Add `--configfile <nuget.config>` only when an explicit configuration is needed. `--output` is a directory; the output name is `<output-id>.<output-version>.nupkg`. Output ID defaults to the upstream ID; add `--output-id <final-id>` to change it.

For dependencies, repeat `--map-package <old-id>=<final-id>@<final-version>` and `--map-assembly <assembly-name>=<actual-final-public-key-token>` as needed. Omitting the token in `--map-assembly <assembly-name>` uses the supplied key's token; use that shorthand only for a dependency actually signed with that key. Maps repair references and nuspec dependencies; they neither download nor sign the mapped dependency.

Verify the output:

```text
nuget-strongname verify-package --input <signed.nupkg> --public-key-token <signing-token>
```

`--public-key-token` asserts a common expected package identity; use it when all relevant assemblies should share that token. For intentionally preserved vendor identities, verify without that assertion and check the reported identities individually.

Subcommand stdout is one JSON document; diagnostics are stderr. Exit 0 means success, 1 means processing/verification failure, and 2 means invalid/missing arguments. Top-level `--help` and `--version` produce plain text. The JSON includes `status`, source/output identity and hashes, `outputPath`, per-assembly results, dependency changes, warnings and errors. Read those fields together with the exit code; never infer success from the presence of an output file.
