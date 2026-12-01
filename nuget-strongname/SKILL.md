---
name: nuget-strongname
description: Upgrade NuGet dependencies in strong-named .NET projects, using upstream packages when already strong-named and otherwise signing packages with NuGetStrongName, repairing dependency references, and switching consumers to verified signed variants.
---

# NuGet Strong Name

Use the latest stable `NuGetStrongName.Tool` CLI by default to integrate package upgrades into the caller's repository. Resolve its version once at the start of each task and use that version throughout the task; an explicit user or repository version takes precedence. This skill performs the workflow during an agent-led upgrade; it does not install an MSBuild hook or a background package watcher.

## Establish the upgrade inputs

Read the caller's project instructions, upgrade plan, package declarations, effective NuGet sources/source mapping, and signing configuration. Preserve the existing central package management or `packages.config` layout. Identify the requested upstream IDs/versions and their affected consumers, including existing custom signed variants. Resolve a custom variant back to its recorded upstream identity; a `-signed` suffix alone is not sufficient evidence of provenance.

When asked for latest versions, determine current stable upstream versions from the configured sources, respect repository exclusions and compatibility/license decisions, and freeze the chosen targets for this run. A locally available signed variant is not the latest upstream release. An explicit target version takes precedence.

Obtain these values from explicit task inputs first, then repository instructions/configuration:

- The caller's package-signing private key path, needed only when signing is required. Preserve that identity across upgrades; the CLI's own build key is never the caller's key.
- The signed-package output feed and output ID/version convention. Reuse the repository's established convention. Without one, propose the same package ID and a distinct NuGet prerelease version such as `1.2.3-signed`; for an upstream prerelease, use a valid version such as `1.2.3-beta.1-signed`. Never shadow the upstream ID/version or overwrite an existing package.
- Existing cross-package identity mappings, a configured tool location, and any explicit tool version override. Read [the CLI reference](references/cli.md) when resolving the latest stable version, acquiring the tool, or preparing commands.

Ask only for unresolved inputs that block the next action. Already strong-named packages need neither a signing key nor an output directory. State the selected packages, intended reference changes, and affected restore/build/test checks before editing. Creating this skill or selecting it automatically does not authorize a broader upgrade, committing, remote publication, or deleting a legacy tool.

## Inspect, then sign only when needed

Run `sign-package` with the requested upstream ID/version and explicit `--repository`, initially without signing/output arguments. Parse stdout as JSON separately from stderr and capture the exit code. Preserve the source report and input SHA-256.

- Exit 0, `status: already-strong-named`, `outputPath: null`: use the original upstream ID/version. Remove an obsolete custom-variant reference for this target when applicable. Preserve vendor identities; do not force the caller's token onto an already valid vendor package.
- Exit 2 with errors specifically identifying required signing arguments: inspection needs a signing pass. Resolve the key, output identity and dependency mappings, then rerun with those inputs. Exit 2 by itself does not mean the package is unsigned.
- Download/authentication failures, invalid inputs, unsupported binary formats, signature failures, or any other error: diagnose the reported problem and leave consumer references unchanged for that package. Do not turn a failed inspection into a successful signing decision.

Inspect the package's managed asset groups and dependency identities when a signing pass is needed. Treat DLLs inside one package as a set: the CLI repairs internal references, cycles and supported friend identities across its TFM/RID groups. Native-only, content and analyzer packages do not become signing targets merely because they are dependencies; the CLI's managed asset scope is `lib/`, `ref/`, and `runtimes/*/lib/`.

For an unsigned reference crossing a package boundary, locate the actual dependency assembly and final package identity. Sign only dependencies required by this upgrade's reference closure, in dependency order where possible. Supply `--map-assembly` for each external assembly reference that must change and `--map-package` for each corresponding nuspec dependency identity/version change. Assembly names are not necessarily package IDs. Use the actual target token; a mapping is not evidence that its target has been signed. For a cross-package cycle, establish all final identities/mappings before signing and verify the complete set together. If this requires rewriting a preserved vendor assembly without its private key, report the blocker rather than replacing its identity.

Recheck initially accepted packages against the final dependency mappings. A package that needed no work in isolation can require nuspec or assembly-reference changes after another package changes identity; rerun inspection with those mappings before accepting its original ID/version. Preserve the original only when the complete upgrade needs no rewrite.

Run the signing command with the caller's key and unique output identity. Require exit 0, `status: signed`, an existing reported `outputPath`, and a successful `verify-package` on that output. Check per-assembly outcomes for every managed TFM/RID asset and inspect warnings, unresolved references, and dependency changes. Token presence alone is not signature verification. The CLI does not rewrite mixed-mode or ReadyToRun images, preserves valid vendor signatures, and reports native-PDB/Authenticode limitations; surface warnings affecting the caller's usage.

An output collision is not permission to overwrite or blindly reuse a package. Reuse an existing artifact only with matching recorded upstream hash, tool version, signing identity and mappings, plus successful verification; otherwise resolve a distinct output identity before proceeding. Keep inputs immutable and generated keys/packages out of the skill and release artifacts.

## Switch references and prove consumption

Update package references only after their selected upstream or signed outputs are accepted. Apply the final ID/version consistently to affected central declarations, project references or `packages.config`, and let the repository's restore workflow update lock files. A replacement package ID also requires updating its consumers. Preserve unrelated upgrades and user changes.

Make the signed feed available through the repository's existing NuGet configuration. If source mapping is enabled, ensure the final signed IDs can resolve from that feed without sending unrelated packages there. Keep machine-specific absolute paths out of shared configuration unless they are the repository's explicit convention. Do not rely on a developer's warm global cache to demonstrate successful integration.

Restore affected consumers with an isolated package cache and the intended sources; inspect `project.assets.json` or the equivalent restore result to confirm the exact final IDs/versions and selected assets. Build the affected strong-named consumers and run relevant tests or representative calls. Treat CS8002 as an error where applicable; modern .NET can omit that warning, so also inspect loaded/reference identities or use a representative runtime call to detect stale null-token references. Retain existing binding redirect/runtime compatibility conventions for Framework projects.

Record upstream and final IDs/versions, upstream/output SHA-256, tool version, signing token, mappings, actual invocations, warnings, restore/build/test results, and unverified scope in the caller's existing upgrade record. Completion requires that the caller actually consumes the verified artifacts; signing success alone is insufficient. Leave failed packages explicitly blocked and avoid presenting partially integrated upgrades as complete. Stage only task-owned explicit paths when project instructions require it; commit and publish only under existing explicit authorization.
