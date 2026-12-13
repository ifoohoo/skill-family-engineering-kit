# Changelog

<!-- release-skill:changelog:start version=0.39.5 locale=en baseline=sha256:7ffe83d6f7675d3a230a2731bdc6b333482be1522958cbbf26f11f52f3d5a1e5 -->
## [0.39.5] - 2026-12-13

Foundation 0.39.5 release adding the -workspace projectId suffix guard and neutral dual-repo naming convention (IDEA-0001), plus Studio CSRF compatibility in runtime monitor registration.

### Added

- Rejects explicit projectId values ending in -workspace (SFC2003), strips -workspace when inferring projectId from directory basenames, documents the organization-neutral <projectId>-workspace / <projectId> convention in docs/git-lifecycle.md, and returns a non-breaking workspaceNaming summary.

### Fixed

- Handles Studio 403 INVALID_CSRF_TOKEN in registerViaHttpOrLocal by fetching a token from GET /api/studio/driver/csrf and retrying monitor registration.

### Upgrade Notes

Adopt in lockstep with all 0.39.5 units; the four top-level CLI commands and Profile SPI remain backwards compatible.
<!-- release-skill:changelog:end version=0.39.5 locale=en -->


<!-- release-skill:changelog:start version=0.39.4 locale=en baseline=sha256:7c1246ae78220e418412c061f0abd2cfcd864bd8be05835b98f953bd9467f2e7 -->
## [0.39.4] - 2026-11-30

Lockstep 0.39.4 release advancing package version coordinate while preserving all four top-level CLI commands and Profile SPI contracts.

### Changed

- Advances package version coordinate to 0.39.4 in lockstep with no CLI or Profile SPI changes.

### Upgrade Notes

Adopt in lockstep with all 0.39.4 units; the four top-level CLI commands and Profile SPI remain unchanged.
<!-- release-skill:changelog:end version=0.39.4 locale=en -->


<!-- release-skill:changelog:start version=0.39.3 locale=en baseline=sha256:e12547967972c8b31c845b6f8a2b3e560f5b1517e8f1c934226a0eb6837da5b7 -->
## [0.39.3] - 2026-11-29

Lockstep 0.39.3 patch release refining Chinese documentation and public site examples while preserving all four top-level CLI commands and Profile SPI contracts.

### Changed

- Advances package version coordinate to 0.39.3 in lockstep and refines Chinese documentation and public site examples.

### Upgrade Notes

Adopt in lockstep with all 0.39.3 units; the four top-level CLI commands and Profile SPI remain unchanged.
<!-- release-skill:changelog:end version=0.39.3 locale=en -->


<!-- release-skill:changelog:start version=0.39.2 locale=en baseline=sha256:64307b213c4ee667afaea71bbb8e5c38716fc8661e99544756133b1d95e058f9 -->
## [0.39.2] - 2026-11-26

Lockstep 0.39.2 update adding precompiled standalone validators for professional-conclusion, session-trace-bundle, and orchestration-blueprint to the offline Quickstart Profile Bundle builder.

### Added

- Projects standalone validators for professional-conclusion, session-trace-bundle, and orchestration-blueprint into offline Quickstart Profile Bundles.

### Changed

- Advances package version coordinate to 0.39.2 in lockstep.

### Upgrade Notes

Adopt in lockstep with all 0.39.2 units; the four top-level CLI commands remain unchanged.
<!-- release-skill:changelog:end version=0.39.2 locale=en -->


<!-- release-skill:changelog:start version=0.39.1 locale=en baseline=sha256:091c9dd8dc6ca234f40d9d3b06c6bc0ca145709db3a2bd92ea67735b5ffbe64e -->
## [0.39.1] - 2026-11-25

Lockstep 0.39.1 patch release: skill-family-kit diagnostic and onboarding subcommands now default to Chinese human-readable text in interactive TTY terminals when neither --json nor --format is passed while keeping deterministic JSON in non-TTY pipes and automation; retires legacy bundled MkDocs site assets in favor of the standalone ifoohoo/skill-family-foundation-site documentation repository.

### Changed

- Defaults check deps, check prereqs, check capability, check host-sim run, check shadowing, adopt-plan apply, and adopt-plan capability to Chinese human-readable output on interactive TTY stdout when --json and --format are omitted, preserving deterministic JSON in non-TTY environments.
- Retires legacy bundled MkDocs site assets and points package homepage and bilingual README documentation links to https://ifoohoo.github.io/skill-family-foundation-site/.

### Upgrade Notes

Adopt all 0.39.1 release units in lockstep. Non-TTY subprocesses and explicit --json / --format json invocations keep identical JSON output; pass --json explicitly when capturing JSON in an interactive terminal.
<!-- release-skill:changelog:end version=0.39.1 locale=en -->


<!-- release-skill:changelog:start version=0.39.0 locale=en baseline=sha256:f66979036566e7c3c07143906a08edd95ef75dfa724583b95b735cd261c6f5ac -->
## [0.39.0] - 2026-11-06

Adds explicit exact runtime-artifact registration through the existing relock APIs and CLI, with future-path support, source separation checks and byte-preserving repeats. Adds CC-BY-NC-SA-4.0 legal text, per-author NOTICE attribution and explicit unknown copyright years through existing custom licensing profiles. Existing MIT, Apache and default registration behavior is retained.

### Changed

- Adds explicit exact runtime-artifact registration through the existing relock APIs and CLI, with future-path support, source separation checks and byte-preserving repeats. Adds CC-BY-NC-SA-4.0 legal text, per-author NOTICE attribution and explicit unknown copyright years through existing custom licensing profiles. Existing MIT, Apache and default registration behavior is retained.

### Upgrade Notes

Adopt all four 0.39.0 release units together and verify new entries in the exact published package. Existing default registration, MIT and Apache behavior is retained.
<!-- release-skill:changelog:end version=0.39.0 locale=en -->


<!-- release-skill:changelog:start version=0.38.0 locale=en baseline=sha256:9ee22cb1f4a5c42f6690ae40caed5983395428ed215804af4d9ddcafaf6c929d -->
## [0.38.0] - 2026-11-06

This Kit release adds the `check skill-surface-bindings` and `check native-projections` CLI actions and their corresponding public APIs, while extending `runStaticReferenceCheck` to support limited `../`-prefixed raw literals for safe fixed file reference validation within strict root containment. The new `runFixedSchemaUseCheck` root-level API enables independent validation of Markdown declarations against actual Schema identity and required fixed version, with optional finite checks of the actual Schema file, the same data binding, and validation before business interpretation.

### Changed

- Added the `check skill-surface-bindings` and `check native-projections` CLI actions and their corresponding public APIs `runSkillSurfaceBindingCheck` and `runNativeProjectionCheck`, which validate skill surface bindings and native projections respectively. Skill surface binding checks identity, parameter-assignment, implementation-path, and protocol-path declarations.
- Native projection checks reuse the four native identity comparisons. Complete Skill file comparison replaces only each unique direct single-line YAML name scalar byte range with a fixed marker, while all other bytes are compared in their original form. Explicitly selected common/platform resource pairs are compared byte-by-byte in entirety, including binary content.
- Discrepancies in direct values, content, permissions, protocols, or resource bytes are recorded as findings. Missing, unsupported, ambiguous, unreadable, or drifting bindings result in insufficient binding and zero comparison; stable, independent bindings are preserved. Domain meaning is interpreted by the caller’s LLM. Mechanical outcomes and actual scope come from the original API return.
- The existing `runStaticReferenceCheck` API is extended to support `literal` fields beginning with one or more consecutive `../`, followed by one or more valid path segments separated by `/`. Segments contain only ASCII letters, digits, dots, underscores, and hyphens, and must not be `.` or `..`. The target path must remain strictly within `root`. `targetRef` is derived via `path.posix.join(baseDir,literal)`, with POSIX lexical normalization applied but the original `literal` preserved. All existing read, closure, and security policies remain unchanged, using the existing package-root API.
- Added `runFixedSchemaUseCheck` root-level API to independently validate $id and schemaVersion=N in Markdown declarations against the actual required 2020-12 Schema version. Optionally verifies that data loading and validation in Python occur prior to business interpretation, only when classifiable. JSON decoding and direct version header reading are permitted ahead of validation and do not constitute business interpretation. Unclassifiable cases make the optional implementation insufficient while preserving stable declaration comparisons. Returns `professional-conclusion` read via `readProfessionalProof` within actual scope; domain applicability and full audit conclusion are the caller’s responsibility.

### Upgrade Notes

All four units adopt version 0.38.0 in lockstep, with no migration required for existing calls. Formal consumption must use the exact published payload and exported package; development observation retains its own object identity. The host saves the actual `professional-conclusion` returned by `runSkillSurfaceBindingCheck` or `runNativeProjectionCheck` and reads it through `readProfessionalProof` within its recorded scope. `runFixedSchemaUseCheck` activates only when explicitly invoked. Plugins must explicitly select the scope within foundation-engineering-check and invoke this API and the public reader directly, not relying on hand-filled results.
<!-- release-skill:changelog:end version=0.38.0 locale=en -->


<!-- release-skill:changelog:start version=0.37.0 locale=en baseline=sha256:d3dab1b367a45cac3362bd7051731899effa853734bfe580baed32bb78e5fd08 -->
## [0.37.0] - 2026-11-05

Engineering Kit 0.37.0 adds runNativeEntryBindingCheck({root, bindings}) and check native-entry-bindings --root <dir> --selection <relative-json> --json. Each binding selects commonManifestRef, commonSkillIndex, platformManifestRef and mappingIndex, then compares four contained identities: platform source versus the selected common manifest, platform physicalName versus the platform Skill frontmatter name, platform logicalName versus the selected common logicalName, and that common logicalName versus the common Skill frontmatter name. sourceRoot strictly equal to '.' is only a directory-base marker of the already-resolved root and is not passed to classifyPathInput or resolveContained. Unsupported or unreadable inputs remain insufficient; supported contradictory values are findings. Resource drift revokes every comparison in dependent bindings, while independent stable findings remain. Existing runPublicSurfaceBindingCheck seven-source six-comparison behavior, peer joint checks, Contracts Schema and Harness algorithms remain unchanged. The original reader retains pass/not_pass logic and adds local scope text for the new entry.

### Changed

- Engineering Kit 0.37.0 adds runNativeEntryBindingCheck({root, bindings}) and check native-entry-bindings --root <dir> --selection <relative-json> --json. Each binding selects commonManifestRef, commonSkillIndex, platformManifestRef and mappingIndex, then compares four contained identities: platform source versus the selected common manifest, platform physicalName versus the platform Skill frontmatter name, platform logicalName versus the selected common logicalName, and that common logicalName versus the common Skill frontmatter name. sourceRoot strictly equal to '.' is only a directory-base marker of the already-resolved root and is not passed to classifyPathInput or resolveContained. Unsupported or unreadable inputs remain insufficient; supported contradictory values are findings. Resource drift revokes every comparison in dependent bindings, while independent stable findings remain. Existing runPublicSurfaceBindingCheck seven-source six-comparison behavior, peer joint checks, Contracts Schema and Harness algorithms remain unchanged. The original reader retains pass/not_pass logic and adds local scope text for the new entry.

### Upgrade Notes

Adopt all four units at 0.37.0; existing callers need no forced migration. Source candidates, local testing, or static exits cannot validate formal channels, installation, loading, or business readiness. Version 0.36.0 does not contain the new entry.
<!-- release-skill:changelog:end version=0.37.0 locale=en -->


<!-- release-skill:changelog:start version=0.36.0 locale=en baseline=sha256:f94ca0f5ba97041dd7c4ea3d2d174facde43a85662b056d3ec0bc64ce80c923d -->
## [0.36.0] - 2026-11-03

Kit introduces the root-level API `runPeerAdapterCheck({root, request, peerRoots})` in version 0.36.0, reusing existing peer requests and actual directory verification without a new CLI. The API fixes the first peer as the anchor and performs N−1 real two-peer calls on the remaining peers, binding before/after filesystem observations and returning the existing `professional-conclusion`. Full health is `complete/ENGINEERING_CLEAR`, an attributable `closure-conflict` from the same actual call is classified as `finding`, mixed unmet conditions as `partial`, and no valid completed pair as `not-performed`, even when failed calls were attempted. Invalid global parameters raise SFC2003, unknown exceptions are thrown directly, and drift causing a pair to become invalid results in its removal from `checked` and withdrawal of its `finding` attribution. The original reader retains the `pass/not_pass` logic, with only the new entry receiving precise scope clarification. Existing `verifyPeerAdapterDirectories`/`verifyHostPeers`, Contracts Schema, Harness algorithms, and four top-level commands remain unchanged. Only joint consistency is assessed; no guarantee is made that every pairwise or internal sub-comparison was executed.

### Changed

- Kit introduces the root-level API `runPeerAdapterCheck({root, request, peerRoots})` in version 0.36.0, reusing existing peer requests and actual directory verification without a new CLI. The API fixes the first peer as the anchor and performs N−1 real two-peer calls on the remaining peers, binding before/after filesystem observations and returning the existing `professional-conclusion`. Full health is `complete/ENGINEERING_CLEAR`, an attributable `closure-conflict` from the same actual call is classified as `finding`, mixed unmet conditions as `partial`, and no valid completed pair as `not-performed`, even when failed calls were attempted. Invalid global parameters raise SFC2003, unknown exceptions are thrown directly, and drift causing a pair to become invalid results in its removal from `checked` and withdrawal of its `finding` attribution. The original reader retains the `pass/not_pass` logic, with only the new entry receiving precise scope clarification. Existing `verifyPeerAdapterDirectories`/`verifyHostPeers`, Contracts Schema, Harness algorithms, and four top-level commands remain unchanged. Only joint consistency is assessed; no guarantee is made that every pairwise or internal sub-comparison was executed.

### Upgrade Notes

Adopt all four units at 0.36.0; existing callers need no forced migration. Source candidates, local testing, or static exits cannot validate formal channels, installation, loading, or business readiness. The formal 0.35.0 package does not contain the new API.
<!-- release-skill:changelog:end version=0.36.0 locale=en -->


<!-- release-skill:changelog:start version=0.35.0 locale=en baseline=sha256:bd365febdc619d1c15d6efc9767e4db3ed34bff5414a221abc998a527bd252ee -->
## [0.35.0] - 2026-11-02

Version 0.35.0 adds optional nodeType to runBranchFieldCheck / check branch-fields, allowing explicit selection of direct comparisons in callbacks or object properties. Existing six-field If requests remain compatible. Exact unique positions and the existing direct-field and string-comparison grammar remain bounded. Results distinguish findings from insufficient checks without executing targets or establishing domain success or exhaustive branch coverage. Public-surface binding behavior is unchanged.

### Changed

- Version 0.35.0 adds optional nodeType to runBranchFieldCheck / check branch-fields, allowing explicit selection of direct comparisons in callbacks or object properties. Existing six-field If requests remain compatible. Exact unique positions and the existing direct-field and string-comparison grammar remain bounded. Results distinguish findings from insufficient checks without executing targets or establishing domain success or exhaustive branch coverage. Public-surface binding behavior is unchanged.

### Upgrade Notes

Adopt all four units at 0.35.0. Set nodeType explicitly for the new comparison selection; existing callers need no forced migration. A candidate, local tests or a static exit code of zero do not establish publication, installation, loading or business success. The existing four-unit release contract still applies.
<!-- release-skill:changelog:end version=0.35.0 locale=en -->


<!-- release-skill:changelog:start version=0.34.0 locale=en baseline=sha256:2d5743f72acbf54ae387b61942b05ed334a80d108e950a0b618d9d550a23bc83 -->
## [0.34.0] - 2026-11-02

Engineering Kit 0.34.0 includes runBranchFieldCheck / check branch-fields for selected ESM if-condition fields and direct Schema properties and enum/const values, plus runPublicSurfaceBindingCheck / check public-surface-bindings for six direct declarations across a selected Skill identity, a complete Python route dictionary, a Method JSON document and four schemas. Neither entry executes targets. Unsupported inputs remain insufficient; supported contradictory values are findings. Public-surface binding drift revokes all comparisons in dependent bindings while independent stable facts remain. Findings and completion are independent; partial is not complete clear. Caller-owned business conditions, schema authority, selection completeness, runtime semantics and full METHOD003 remain outside the mechanical result.

### Changed

- Engineering Kit 0.34.0 includes runBranchFieldCheck / check branch-fields for selected ESM if-condition fields and direct Schema properties and enum/const values, plus runPublicSurfaceBindingCheck / check public-surface-bindings for six direct declarations across a selected Skill identity, a complete Python route dictionary, a Method JSON document and four schemas.

### Upgrade Notes

Use Engineering Kit and foundation-adoption-review 0.34.0 for the new scopes. Existing entrypoints remain compatible, with no mandatory migration for old consumers. Contracts and Harness have no new mechanism behavior and move only in lockstep version and necessary derivations. Version 0.33.0 remains an unpublished source candidate; 0.34.0 combines both capabilities. Local candidates do not establish remote publication or authorization; the four units require formal verification before overall publication is claimed.
<!-- release-skill:changelog:end version=0.34.0 locale=en -->


<!-- release-skill:changelog:start version=0.33.0 locale=en baseline=sha256:0ce88919847c37c263661a47fe971b211f5c753a3196eb31044e00d27355a999 -->
## [0.33.0] - 2026-11-01

Engineering Kit 0.33.0 adds runBranchFieldCheck and check branch-fields to compare explicitly selected if-condition fields and string literals with direct properties and enum/const declarations. It reads complete ESM and Schema files without importing or executing target code. Unsupported syntax, references or constraints remain insufficient; a field without enum/const contributes field location only. Only the documented closed sibling conditional-required shape can be excluded; those conditions, whole-object validity and business success remain unchecked. Strict reads and the resource closure bind observed bytes and invalidate affected observations on drift.

### Changed

- Engineering Kit 0.33.0 adds runBranchFieldCheck and check branch-fields to compare explicitly selected if-condition fields and string literals with direct properties and enum/const declarations.

### Upgrade Notes

The new API requires Engineering Kit 0.33.0; the corresponding optional Skill scope requires foundation-adoption-review 0.33.0. Existing entrypoints and compatible contracts remain available. Local candidate versions do not establish remote publication or authorize external actions.
<!-- release-skill:changelog:end version=0.33.0 locale=en -->


<!-- release-skill:changelog:start version=0.32.0 locale=en baseline=sha256:71e318ce3d91de0e09d56cae52100ff59b856812cdff0d2db21800fe3d76b41e -->
## [0.32.0] - 2026-11-01

Engineering Kit introduces `runSourceGeneratedCheck({root, declaration})` and extends the `check` action with a `source-generated` sub-action, enabling mechanical identification of `sourceRoots` and `generatedRoots` pairs that are equal after limited lexical normalization within the same mapping. Only fixed roots in the same mapping are compared; cross-mapping generated artifacts are allowed as downstream sources. Dynamic paths, unsupported structural forms, or non-equivalent ancestor relationships are explicitly treated as limitations. The check operates on actual declaration files read via strict-read, with receipts bound to resource closure’s byte-level content. Windows-style relative paths are normalized only after successful strict read, without altering pre-read safety handling. Results are returned as `professional-conclusion`, preserving original request, location, conflicts, deficiencies, and actual byte sources. Detection and completeness are expressed independently—partial outcomes are retained when findings exist but unknowns remain. Closure mismatches or failures downgrade validity.

### Changed

- Engineering Kit introduces `runSourceGeneratedCheck({root, declaration})` and extends the `check` action with a `source-generated` sub-action, enabling mechanical identification of `sourceRoots` and `generatedRoots` pairs that are equal after limited lexical normalization within the same mapping

### Upgrade Notes

The new API and CLI are optional and require Engineering Kit 0.32.0; the corresponding Skill support is available in foundation-adoption-review 0.32.0. Existing consumers using older versions remain unaffected and continue operating under compatible contracts. The check does not expand the fixed path subset of `sourceRoots/generatedRoots` or extend Windows native eligibility. The new shared schema is an optional read contract, does not imply prior adoption in legacy projects, and does not mandate migration. It does not prove full Foundation review, SFA-ARTIFACT-030@2 compliance, reverse dependencies, generation outcomes, or release eligibility.
<!-- release-skill:changelog:end version=0.32.0 locale=en -->


<!-- release-skill:changelog:start version=0.31.0 locale=en baseline=sha256:51cc2bd4e4aec5e5821cd4838503a678a91b0eb0ca24e66e8275d1530d5904a9 -->
## [0.31.0] - 2026-11-01

Adds package-root runSelectedArtifactCheck({root, artifacts}) and selected-artifacts sub-action under existing check. Validates selected files using adopted self-contained JSON Schema and trusted SHA256, with results tied to input, origin receipt, and closure. Structure and byte checks are independent; findings and partial results may coexist. Returns existing professional-conclusion, interpreted by reader as local outcomes.

### Changed

- Introduces runSelectedArtifactCheck({root, artifacts}) at package root and selected-artifacts under check. Performs real validation on selected files using adopted schema and trusted SHA256.

### Upgrade Notes

All four units must upgrade to exactly 0.31.0. Only reads; no tree scanning, target execution, network access, or file writes. Supports draft-07 and 2020-12 synchronous object schemas. Unsupported inputs, known read failures, $id cache mismatches, and resource drift are recorded as deficiencies. The caller retains responsibility for schema adoption, baseline trust, version and file facts, platform semantics, and artifact set integrity. baseline.version is only a label; version constraints are expressed via const/enum in the adopted schema. Local ENGINEERING_CLEAR does not imply complete engineering review, host installation/update/enable, or business operation success.
<!-- release-skill:changelog:end version=0.31.0 locale=en -->


<!-- release-skill:changelog:start version=0.30.0 locale=en baseline=sha256:28d4ca4dd7c27c8887b1a8bbc2e1a2c184e2edf52872a0d194ee371e6bde0eaa -->
## [0.30.0] - 2026-10-31

Adds read-only API runStaticReferenceCheck({root, references}) for actual fixed file references confirmed by the caller.

### Added

- Each sourceRef, line, literal, and baseDir independently binds the source, base directory, target, and actual digest without silently dropping requests.
- Supports fixed ASCII relative paths. Source mismatch, dynamic or unsupported paths, unreadable files, and closure insufficiency produce ENGINEERING_CHECK_INCOMPLETE.

### Changed

- The existing proof reader describes the new entry as a check of selected fixed file references. The four top-level commands remain unchanged; no CLI was added.

### Upgrade Notes

Pin all four release units to exactly 0.30.0. The caller must confirm actual calls, base directories, selection coverage, and source digests against the frozen target. ENGINEERING_CLEAR covers only the selected references, not a complete Foundation static review or host installation, update, activation, or business execution.
<!-- release-skill:changelog:end version=0.30.0 locale=en -->


<!-- release-skill:changelog:start version=0.29.0 locale=en baseline=sha256:9b104f2a7781547c08c6ad26d8e0e51990625dcf6a7bef807973e53251780247 -->
## [0.29.0] - 2026-10-26

Engineering Kit 0.29.0 advances in lockstep with the initialization Plugin, retaining the four top-level commands without new public APIs.

### Changed

- Version alignment only; scaffold, adopt-plan, projection, and check retain their existing contracts.

### Upgrade Notes

Pin all four release units to exactly 0.29.0. This version does not add a command or change existing mechanism boundaries.
<!-- release-skill:changelog:end version=0.29.0 locale=en -->


<!-- release-skill:changelog:start version=0.28.0 locale=en baseline=sha256:f59cb340fed6a8bf6f2f6336661fa232f961a07c38fca4272ac89851016a2943 -->
## [0.28.0] - 2026-10-24

Engineering Kit 0.28.0 retains the four top-level commands and introduces Windows projection, package entry handling, and bounded WorkBuddy session permission input.

### Added

- Windows uses projection-plan v2, projection-manifest v3, and projection-receipt v3. runProjection requires explicit operationId (lowercase UUID v4), validationTimeoutMs (integer milliseconds), and cooperativeWriters=true. The target root binding is captured internally, not supplied by the caller.

### Changed

- Projection creates authorized parent directories safely, applies files once through applyFileSet v2, and keeps recovery materials classified by the public read-only inspector. Standard npm.cmd and pnpm.cmd entries are bound to the selected real installation.
- The WorkBuddy driver accepts its exact supported Node launcher form and an optional declared workbuddy-settings.local.json fixture for the current session. This remains the selected manual WorkBuddy path, not automatic support for every host.

### Upgrade Notes

Pin all four units to 0.28.0 and follow the Windows API arguments instead of replaying old Windows projection documents. POSIX projection inputs and defaults remain unchanged. Use independent-file package import on Windows. DocRender generation migration is designed but not implemented in its consumer; this release does not claim that migration is complete.
<!-- release-skill:changelog:end version=0.28.0 locale=en -->


<!-- release-skill:changelog:start version=0.27.1 locale=en baseline=sha256:b7e60e0e3bbda78ee3f278ef9f86ff545782f79f8947c90d7eb496e715d7ccde -->
## [0.27.1] - 2026-10-21

Engineering Kit 0.27.1 keeps the four top-level commands and teaches the existing engineering update to accept a register-existing manifest that omitted the managed lock. Published 0.27.0 bytes, tags, and npm packages are unchanged.

### Changed

- New register-existing manifests list `.foundation/file-registry.json`, `skill-family.project-manifest.json`, and `skill-family.managed-file-lock.json` in `managedFiles`.
- When the registry already lists the lock as kit-managed and `managedFiles` omits only that path, `runProjection({ root, engineering })` adds the path and rewrites the manifest and lock together. A lock the registry does not declare is still refused with no write.
- The package moves to 0.27.1 with the other three units. Contracts specification remains 1.20.0. Published 0.27.0 capabilities are not redone.

### Upgrade Notes

Pin the three Foundation npm packages and the independent Plugin to exactly 0.27.1. Contracts specification 1.20.0 remains a separate coordinate. This note does not replace post-publish verification and does not rewrite 0.27.0.
<!-- release-skill:changelog:end version=0.27.1 locale=en -->


<!-- release-skill:changelog:start version=0.27.0 locale=en baseline=sha256:788200e7009ed97f33b3b4d407854f84ca89240b9a9ee02043413898ba95a66c -->
## [0.27.0] - 2026-10-21

Engineering Kit 0.27.0 adds the public function `runRegisterExisting` and the CLI sub-action `skill-family-kit check register-existing` under the existing `check` command. The four top-level commands remain `scaffold`, `adopt-plan`, `projection`, and `check`. The sub-action is the only legal first write of `.foundation/file-registry.json`, `skill-family.project-manifest.json`, and `skill-family.managed-file-lock.json` into a nonempty root that already has a valid `profile.json`. Relock never seeds. Scaffold still refuses nonempty directories. Adopt-plan remains read-only. Projection still requires an existing legal registry.

### Changed

- Add the public function `runRegisterExisting` and the CLI `skill-family-kit check register-existing`. The API `root` must be an absolute project working directory; the CLI resolves the current directory or a relative path to an absolute path first. `--handwritten` is required and non-empty.
- Missing all three closed-world documents yields exclusive create. All three present and byte-identical yields idempotent success with zero write. Any other combination, class overlap, or drifted bytes refuses with zero overwrite.
- Relock still never seeds a missing registry. Scaffold still refuses nonempty directories. Adopt-plan remains strictly read-only. Projection and later relock still require an existing legal registry.
- The package moves to 0.27.0 with the other three units. Contracts specification remains 1.20.0. Published 0.26.0 capabilities are unchanged and are not redone.

### Upgrade Notes

Pin the three Foundation npm packages to exactly 0.27.0 and keep the independent Plugin at that release version. Contracts specification 1.20.0 remains a separate coordinate from npm package versions. Consume the actual published version's public interfaces and sources. First nonempty registration does not prove business qualification or completed initialization. This note does not replace post-publish verification.
<!-- release-skill:changelog:end version=0.27.0 locale=en -->


<!-- release-skill:changelog:start version=0.26.0 locale=en baseline=sha256:f92651ad31301672d84ced913199520f2f7868c15881a51766064a9a2b11922c -->
## [0.26.0] - 2026-10-17

Version 0.26.0 extends shared read-only static loading checks to seven hosts through the existing runHostLoadingCheck function and skill-family-kit check host-loading CLI action. The four top-level commands scaffold, adopt-plan, projection, and check remain unchanged; no new top-level command or public API is added. Checks do not start hosts, models, hooks, or scripts, access the network, or write files.

### Changed

- Add shared static loading checks for seven hosts. The exact host versions, categories, and project directories are listed in the authoritative [NATIVE_HOSTS table](src/host-loading-native.mjs); this internal table is not a package-root public export.
- Retain Codex CLI 0.154.0 project .agents/skills support and its existing activationRules mechanism.
- Apply each host’s own discovery, parsing, ignore, name-competition, and local-file flag rules. Report Cursor menu, completion, and model metadata separately.
- Only modelMetadata.* for Cursor CLI 2026.09.10-fd3934a may use source-reviewed-unexecuted, labeled “源码核实、未作原生运行校准” (source reviewed; not calibrated through native execution). This is not native runtime calibration and does not mean the check starts the host.
- Other native-observed markers mean the check uses previously calibrated native rules; they do not mean this check starts the host.
- The API project root must be an absolute working directory; the CLI resolves relative input to an absolute path first. A missing or unbindable project root returns 2. A missing, non-directory, or empty skill container within an existing project returns 1. Proven local loading blockers return 1; specific uncovered behavior or unknown competition returns 2 and takes precedence over 1. A fully covered static scope without blockers returns 0; normal skills cannot mask blockers or uncovered behavior. Only Codex supports activationRules; the seven other hosts accept only omission or null, and any other value, including an empty array, returns 2.
- Retain link-containment and read boundaries. Uncalibrated actual competition, uncalibrated WorkBuddy optional metadata or version-source forms and icon resolution, Cursor completion string false, and CodeBuddy block scalars without proven equivalence remain specifically uncovered. Do not guess success or return 2 permanently for all ordinary input.
- Exit 0 proves only static-check success. It does not prove final activation, installation, update, session selection, real triggering, or business execution. Codex evidence cannot establish calibration for other hosts.

### Upgrade Notes

Pin skill-family-engineering-kit, skill-family-contracts, skill-family-harness-node, and the independent Plugin to exactly 0.26.0 in lockstep. Contracts specification 1.20.0 remains separate from package versions and does not advance with Kit. Consume actual published public interfaces for the exact host version and category. Release notes do not replace post-publish verification or formal consumer acceptance. Exit 0 is not an upgrade-safety guarantee or evidence of production validation.
<!-- release-skill:changelog:end version=0.26.0 locale=en -->


<!-- release-skill:changelog:start version=0.25.0 locale=en baseline=sha256:94f4c9be64b930538ffaccf847dadf49baad796b513c142205a18f631d50e66c -->
## [0.25.0] - 2026-10-15

Engineering Kit 0.25.0 adds the public function `runHostLoadingCheck` and the CLI sub-action `skill-family-kit check host-loading` under the existing `check` command. The four top-level commands remain `scaffold`, `adopt-plan`, `projection`, and `check`. The check covers only Codex CLI 0.154.0 project `.agents/skills`. Unknown coverage returns exit code 2. A static result does not prove install, session selection, or business execution.

### Changed

- Add the public function `runHostLoadingCheck` and the CLI `skill-family-kit check host-loading`. The API `root` must be an absolute project working directory; the CLI resolves the current directory or a relative path to an absolute path first.
- Only `hostId=codex`, `hostVersion=0.154.0`, and `pathCategory=codex-project-skills` are calibrated, and that category's relative path must remain `.agents/skills`. The check statically reads `SKILL.md` and the optional Codex 0.154.0 skill metadata YAML under `agents/` beside `SKILL.md`. It does not start a host, model, hook, or script, and writes nothing.
- Other hosts or versions, or an unknown path category, return exit code 2. A missing skill entry, or a scope that contains only product-filtered targets, returns 1. A static pass does not prove real install, session selection, or business execution.
- The package moves to 0.25.0 with the other three units. Contracts specification remains 1.20.0. Published 0.24.1 capabilities are unchanged and are not redone.

### Upgrade Notes

Pin the three Foundation npm packages to exactly 0.25.0 and keep the independent Plugin at that release version. Contracts specification 1.20.0 remains a separate coordinate from npm package versions. Consume the actual published version's public interfaces and sources. A static check pass does not prove real install, session selection, or business execution. This note does not replace post-publish verification.
<!-- release-skill:changelog:end version=0.25.0 locale=en -->


<!-- release-skill:changelog:start version=0.24.1 locale=en baseline=sha256:60780ae0d34a8e8fcc016ebb188586876b9c31ceafb0c02a826db8e449e43729 -->
## [0.24.1] - 2026-10-12

Engineering Kit 0.24.1 advances only to keep the existing four-unit lockstep contract for the Foundation documentation patch. It adds no capability, API, Schema, protocol, or mechanism.

### Changed

- Update only the package coordinate and its managed version projections; existing capabilities, parameters, and failure boundaries remain unchanged.

### Upgrade Notes

Pin the three Foundation npm packages to the exact same version and keep the independent Plugin at that release version. Contracts specification 1.20.0 remains a separate coordinate from npm package versions. Use the actual published version's public interfaces and sources; this note does not replace post-publish verification.
<!-- release-skill:changelog:end version=0.24.1 locale=en -->


<!-- release-skill:changelog:start version=0.24.0 locale=en baseline=sha256:ab4ce0e2c0eb82f9d7b97bd2d48a040965596785dab29dd8898dbe5730acd303 -->
## [0.24.0] - 2026-10-07

Engineering Kit 0.24.0 adds explicit persistent-tool-lock registration within the existing check relock transaction. The four top-level commands remain scaffold, adopt-plan, projection, and check. This note records the local lockstep candidate, not completed remote publication or real-consumer adoption.

### Changed

- The API registrationClass accepts only handwritten or trackedToolLocks; the CLI uses --registration-class. The default remains handwritten, including its existing automatic discovery when the files list is absent or empty.
- The trackedToolLocks mode requires an explicit non-empty files list, supplied with --files in the CLI. Every path must identify an existing ordinary file inside the target. It does not discover tool locks automatically or infer tool semantics from names or content.
- The same transaction initializes entries when classes.trackedToolLocks is absent, then appends the explicit paths. An existing malformed class or non-array entries is refused before the first write. Other classes remain unchanged.
- Only .foundation/file-registry.json and skill-family.managed-file-lock.json are updated. Tool-lock content is excluded from managed hashes, so a later provider update does not itself cause managed drift. Existing path, symlink, prior-registration, state-document, and managed-drift refusals remain. A mid-publication failure still exposes publicationState; no atomic rollback of both documents is promised.
- The package moves to 0.24.0 with the other three units. Contracts stays specification 1.20.0, with no new contract object, Harness mechanism, or report kind. Historical 0.23.1 notes remain unchanged.

### Upgrade Notes

Pin all three Foundation npm packages to exactly 0.24.0. The new registration mode belongs to this candidate and is not a published 0.23.0 capability; adoption depends on the corresponding released public interface. Complete consumer, initialization, and release qualification remain to be verified.
<!-- release-skill:changelog:end version=0.24.0 locale=en -->


<!-- release-skill:changelog:start version=0.23.0 locale=en baseline=sha256:6220b2be13af0cfb071f46ab481b1ecec5d1f0ce176cbb8cb6cc28ea9d0a7e3d -->
## [0.23.0] - 2026-09-26

Engineering Kit 0.23.0 keeps the four top-level commands and adds family proof creation and proof reading for a complete static professional review. This note records the local lockstep candidate only; it does not claim remote publication or real-host acceptance.

### Added

- Adds `check proof-create`, which projects one caller-supplied static review result into a single exclusive Foundation conclusion. It checks the review structure and writes the family result; it does not scan the target again, authenticate authorship, or overwrite an existing conclusion.
- Adds `check proof`, which reads one existing Foundation-family proof and explains its public code. It does not scan the target, follow paths inside `details`, or authenticate authorship.
- Records `FOUNDATION_STATIC_CLEAR` only when every applicable selected static item passes, `FOUNDATION_STATIC_FINDINGS` when a real finding is present, and `FOUNDATION_STATIC_INCOMPLETE` when coverage is unfinished, evidence is insufficient, or every selected item is not applicable. Existing `ENGINEERING_*` codes stay limited to the previous declaration branches.

### Changed

- Moves the package coordinate to 0.23.0 together with Contracts, Harness, and the adoption Plugin. The Contracts specification remains 1.20.0, and this package adds no new contract object or Harness mechanism.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.23.0. The Kit projects and reads the family result; the engineering judgment stays with `foundation-engineering-check`. Remote publication and real-host verification are outside this note.
<!-- release-skill:changelog:end version=0.23.0 locale=en -->


<!-- release-skill:changelog:start version=0.22.0 locale=en baseline=sha256:5eeae7aaee659b91fd9d412ff5a0651d49e90fbcb020ffdb335d25845d590ef3 -->
## [0.22.0] - 2026-09-18

Engineering Kit 0.22.0 keeps the four top-level commands and adds declared engineering-declaration checking plus explicit professional-conclusion output inside the existing `check` command.

### Added

- Adds declared engineering-declaration checking with a declaration version and an entry branch, reading only the version source and physical entry a project explicitly registers and never executing the target.
- Adds optional professional-conclusion output that only `runCommand('check')` and the entry action may exclusively create, and only when the caller supplies an existing output root and a contained relative path.

### Changed

- The default `check` diagnosis and the pure `runChecks`/`runEntryContractCheck` functions remain read-only; a missing output root or an existing conclusion entry is rejected instead of created or overwritten.
- Publishes the 0.22.0 capability catalog with the new `foundation.harness.file-set-recovery` entry projected from Contracts 1.20.0.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.22.0. Declarative checking proves only that a registered version source and entry agree structurally; it does not prove the target executed, and business interpretation of a conclusion remains outside Foundation.
<!-- release-skill:changelog:end version=0.22.0 locale=en -->


<!-- release-skill:changelog:start version=0.21.0 locale=en baseline=sha256:308114b76ba97466f58479dd0d5e4251ea8efba6ad291afc65236f26170229c5 -->
## [0.21.0] - 2026-09-11

Engineering Kit 0.21.0 adds `prepareHostVerification` for preparing one bounded Cursor invocation and reading its digest-bound private output through the existing host-verification path.

### Added

- Adds `prepareHostVerification`, which derives the fixed driver request, contained invocation directories, frozen snapshots, and private bindings from caller-owned candidate, workload, Skill, workspace, fixture, prompt, executable, and state-root inputs.
- Adds `readInvocationStream` to the frozen preparation object so callers can read stdout or stderr only after the result, request, evidence-root binding, stream digest, and byte count match.

### Changed

- Rechecks bindings and source snapshots before process spawn, then compares the installed Skill closure digest before session creation or probing; drift and post-install digest mismatches fail closed.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.21.0. The new preparation API supports only one declared Cursor Skill with the packaged `cursor-agent-print-v1` driver; workload meaning, domain assertions, release freshness, and cleanup remain caller responsibilities.
<!-- release-skill:changelog:end version=0.21.0 locale=en -->


<!-- release-skill:changelog:start version=0.20.0 locale=en baseline=sha256:4ea3064e77b2e33e76d1476f02f7d22920638e872cb87c098e8260f617081313 -->
## [0.20.0] - 2026-09-10

Engineering Kit 0.20.0 adds Cursor project Skill projection and a fixed Cursor Agent verification driver on the existing host-verification path.

### Added

- Registers `.cursor/skills` as the Cursor project Skill root while preserving manual lifecycle planning.
- Adds `cursor-agent-print-v1` with fixed workspace, ask-mode, sandbox, JSON output, version, and failure checks.

### Changed

- Qualifies project-level Skill discovery through Cursor CLI menu discovery and one explicit invocation, without requiring a duplicate IDE check.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.20.0 and rebuild official Bundles. Cursor stays manual/developer-preview; the driver does not add automatic trust, model selection, or Marketplace lifecycle management.
<!-- release-skill:changelog:end version=0.20.0 locale=en -->


<!-- release-skill:changelog:start version=0.19.3 locale=en baseline=sha256:a75e6ad165b31be8764c3f7e1b8048120f431d5da29e7bfdff5e4338d8fa896a -->
## [0.19.3] - 2026-09-08

Engineering Kit 0.19.3 aligns its package, release documentation, and generated projections with the Foundation Adoption Review Qoder distribution patch. Public commands and behavior are unchanged.

### Changed

- Aligns the package version, release documentation, and verified public package projection with Foundation 0.19.3 without adding a command, capability, or adapter path.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.19.3 and rebuild official Bundles under the existing source-identity and integrity rules. The capability catalog, host descriptors, drivers, since values, and maturity are unchanged.
<!-- release-skill:changelog:end version=0.19.3 locale=en -->


<!-- release-skill:changelog:start version=0.19.2 locale=en baseline=sha256:b4a9f795a1264bc28c9d37378a1d92eb4fd8c1e023506fbe6f5752b08842e2f0 -->
## [0.19.2] - 2026-09-08

Engineering Kit 0.19.2 aligns its package version and generated projections with the Foundation Adoption Review distribution patch. Public commands and behavior are unchanged.

### Changed

- Aligns the package version, release documentation, and necessary generated projections with Foundation 0.19.2 without adding a command, capability, or adapter path.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.19.2 and rebuild official Bundles under the existing source-identity and integrity rules. The capability catalog, host descriptors, drivers, since values, and maturity are unchanged.
<!-- release-skill:changelog:end version=0.19.2 locale=en -->


<!-- release-skill:changelog:start version=0.19.1 locale=en baseline=sha256:199e48a82f8d08629d98f1286a964cbf98ba5850efe65183adfc353cfe9f3610 -->
## [0.19.1] - 2026-09-08

Engineering Kit 0.19.1 projects the compatible batch stream and result-contract fixes into the existing official Bundle.

### Fixed

- Carries the corrected Harness transfer behavior and Contracts result Schema without adding a second implementation or a new Kit command.
- Clarifies in the bundled capability catalog that preflight rejection invokes no mechanism, output-capacity rejection may follow execution of the current item, and output-channel failure may leave partial bytes sent.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.19.1 and rebuild official Bundles under the existing source-identity and integrity rules. The capability remains candidate with since 0.19.0; a catalog match is not a stable adoption declaration.
<!-- release-skill:changelog:end version=0.19.1 locale=en -->


<!-- release-skill:changelog:start version=0.19.0 locale=en baseline=sha256:d3b79ce1564df3e0dc0f0abc1af616817550044de73f9b05b57a5dd65fd47dae -->
## [0.19.0] - 2026-09-07

Engineering Kit 0.19.0 projects the new batch transport into the official offline Bundle and registers the mechanism-batch capability in the built-in catalog.

### Added

- The official Bundle projection now carries runMechanismCliBatch, the --batch CLI mode, the two mechanism-batch Schemas, and the frozen batch capacity policy with unchanged source identity, digest, and integrity handling.
- The capability catalog adds foundation.harness.mechanism-batch with since 0.19.0 and stability candidate, together with intent, failure semantics, and direct test references.

### Changed

- Adoption guidance documents batch selection rules: same-process calls keep the existing object entry; independent cross-process canonical-json requests within capacity are batch candidates; dependent or oversized requests keep the original path.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.19.0 and rebuild official Bundles after upgrading per the existing package identity and provenance rules. The catalog entry is candidate: a catalog match is not a stable adoption declaration.
<!-- release-skill:changelog:end version=0.19.0 locale=en -->


<!-- release-skill:changelog:start version=0.18.0 locale=en baseline=sha256:9c6fe9859fb75316937790054ae7d45bfc21d38ce97d8e650d7da18757a462c5 -->
## [0.18.0] - 2026-09-05

Engineering Kit 0.18.0 projects the stable Harness replaceFixedSetAtomic export into the existing offline Quickstart Bundle.

### Added

- The existing candidate Bundle now carries the stable fixed-set replacement source, loader, native closure, and replaceFixedSetAtomic export without adding a parallel implementation or a new Kit command.

### Changed

- Moves the package version to 0.18.0 together with Contracts and Harness while preserving runProjection as the Bundle write and authorization boundary.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.18.0 and rebuild managed Bundles from those exact installed package bytes. Bundle consumers receive the same non-idempotent replacement semantics and must not retry post-commit or indeterminate outcomes blindly.
<!-- release-skill:changelog:end version=0.18.0 locale=en -->


<!-- release-skill:changelog:start version=0.17.0 locale=en baseline=sha256:c09a3edaeab4e9f29527900bff5baaa7f7be185a9270ce81f450fab8ec9fb16f -->
## [0.17.0] - 2026-09-01

Engineering Kit 0.17.0 separates CodeBuddy from WorkBuddy host verification and adds an opt-in structural comparison against a provider-owned engineering baseline.

### Added

- Adds the codebuddy-print-v1 driver for CodeBuddy project discovery under .codebuddy/skills while preserving the existing workbuddy-codebuddy-print-v1 driver and WorkBuddy layout.
- Adds describeSkeletonReferenceImplementation and returns its identity from scaffoldTarget.
- Adds the paired adopt-plan options --engineering-baseline and --compare-skeleton. The result reports reference-only, target-only, entry-type, and file-class differences without declaring compliance, equivalence, severity, or waivers.

### Changed

- Adds skill-family-kit check entries --root . to the generated public-plugin check script; other profiles keep their existing check command.
- Keeps host-managed login state, domain acceptance, and real-host qualification under consumer ownership.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.17.0. CodeBuddy and WorkBuddy are separate host routes even when they consume the same plugin payload. Baseline comparison is read-only and opt-in; the baseline provider still owns rule semantics and publication.
<!-- release-skill:changelog:end version=0.17.0 locale=en -->


<!-- release-skill:changelog:start version=0.16.0 locale=en baseline=sha256:47c81698bf9458edc28ec1e198e43ad6f961db4249f606426a4b83664872a5d8 -->
## [0.16.0] - 2026-08-31

Engineering Kit 0.16.0 tightens the candidate host-verification regression around one common workload and consumer answer across five fixed drivers.

### Changed

- Verifies that all five fixed host drivers consume the same candidate bindings and expose the caller's business answer through the existing runHostVerification path.
- Keeps host-managed state, domain acceptance, and real-host qualification outside Foundation; no new Kit command or lifecycle capability is added.

### Upgrade Notes

The five-host check exercises the existing candidate API and does not turn a fixture or test result into real-host qualification. Consumers still own domain assertions and host authorization.
<!-- release-skill:changelog:end version=0.16.0 locale=en -->


<!-- release-skill:changelog:start version=0.15.0 locale=en baseline=sha256:8b3c67e9fe98dd14ad7b43220440311cb046d10070f16dd6c83d47d3351efbf5 -->
## [0.15.0] - 2026-08-29

Engineering Kit 0.15.0 adds fixed native-lifecycle and Kimi directory qualification entries.

### Added

- Adds closed 12-stage Qoder and WorkBuddy lifecycle fixture parsing.
- Adds Kimi directory qualification with driverVersion 1.0.0 and CLI 0.39.1 admission.

### Changed

- Qualification compares Contracts and Harness versions directly with KIT_VERSION.

### Upgrade Notes

Fixtures prove parser wiring only; consumers own formal process, directory, and domain acceptance observations.
<!-- release-skill:changelog:end version=0.15.0 locale=en -->


<!-- release-skill:changelog:start version=0.14.0 locale=en baseline=sha256:ae68c432972367cf4f77239dcad446fe4d15fc73e6042f70bd0a7b67041f93b9 -->
## [0.14.0] - 2026-08-28

Engineering Kit 0.14.0 adds capability discovery, migration guidance, consumer contract-test wiring, and an explicit qualification entrypoint.

### Added

- Adds read-only capability assessment through adopt-plan and the list-capabilities CLI mode.
- Adds consumer contract-test scaffolding guidance and the explicit qualification command for real-host evidence.

### Changed

- Documents separate candidate discovery, migration completion, contract integration, and real-host qualification conclusions.

### Upgrade Notes

Pin all three Foundation packages to 0.14.0. Capability assessment and migration planning write no files; contract vectors and official fakes prove wiring only; qualification remains an explicit consumer-owned activity.
<!-- release-skill:changelog:end version=0.14.0 locale=en -->


<!-- release-skill:changelog:start version=0.13.0 locale=en baseline=sha256:b9eed0b2361ff46c23ddd903b98b7059d9ceed8329f846010cb4a943101ec9a3 -->
## [0.13.0] - 2026-08-26

Engineering Kit 0.13.0 is a source candidate for complete plugin verification with separate installation, discovery and invocation facts.

### Added

- Adds the permanent candidate root entry runPluginVerification({ request, bindings, hostsRoot }).
- Preserves complete plugin layouts and exposes installation observations without taking over caller acceptance policy.

### Upgrade Notes

Pin the three packages together. Existing runHostVerification and verifyHostVerificationBindings remain available for single-Skill verification. Every actual host/source combination still needs qualification; no publication or consumer mechanism removal is implied.
<!-- release-skill:changelog:end version=0.13.0 locale=en -->


<!-- release-skill:changelog:start version=0.12.0 locale=en baseline=sha256:6000579dc8b473dbeda1832274d971df0c4f3a62a90c973184dd70e59ffc8602 -->
## [0.12.0] - 2026-08-26

Engineering Kit 0.12.0 extends bounded real-host verification from two to five fixed built-in drivers.

### Added

- Extends runHostVerification with three fixed built-in drivers while retaining the Kimi and WorkBuddy raw-byte behavior.

### Changed

- Uses the classic plugin-root/skills/skill-id layout for the plugin-directory driver and validates complete JSONL event streams before accepting execution.
- Keeps output meaning with consumers and applies strict text decoding only to the three new text-protocol drivers.
- Registers Qoder as manual for host support and descriptor maturity, while its real-host verification capability remains candidate.

### Fixed

- Rejects malformed protocol tails, invalid UTF-8 in text-protocol drivers, and version suffixes outside each driver's fixed format before they can support a successful public result.

### Upgrade Notes

Pin all three Foundation packages to 0.12.0. Existing runHostVerification and verifyHostVerificationBindings entrypoints and request identities remain unchanged. Reuse the host's existing login state; Foundation does not isolate authentication, freeze model identity, disable host tools, or decide domain PASS/FAIL. Qoder verification grants no build, plan, apply, install, update, uninstall, or rollback capability. The executable digest is a preflight observation and member snapshots cover only the declared members at the two observed times.
<!-- release-skill:changelog:end version=0.12.0 locale=en -->


<!-- release-skill:changelog:start version=0.11.0 locale=en baseline=sha256:108e261312b0838af53184710453fe19f369a9ea10ac5d1fc3e829e919d0f99d -->
## [0.11.0] - 2026-08-25

Engineering Kit 0.11.0 adds a candidate real-host verification API and ships the registered host Profile closure.

### Added

- Adds runHostVerification for one fresh, bounded Kimi or WorkBuddy invocation reusing the caller's existing login state, and verifyHostVerificationBindings for pure result composition.
- Recomputes closure and stream digests from raw bytes and keeps private evidence outside the public result.
- Ships the registered host Profile closure through bundledHostProfilesRoot().

### Changed

- Manual Profiles retain their lifecycle restrictions; host verification does not grant build, plan, apply, install, update, uninstall, or rollback support.

### Upgrade Notes

The 0.11.0 host-verification API is candidate-only. It does not own domain PASS/FAIL, release state, or automatic login, and it claims no authentication isolation, unchanged credentials, fixed model identity, or disabled host tool capability. executableSha256 is a point-in-time preflight observation, not proof of the executed image; the caller exclusively controls that namespace. Foundation retains session directories, and the caller cleans its outer temporaryRoot after inspection.
<!-- release-skill:changelog:end version=0.11.0 locale=en -->


<!-- release-skill:changelog:start version=0.10.0 locale=en baseline=sha256:fc575df3b8c5f7a0d819090ce9637f8cdc654c277892fe3f14149d5cc1746b24 -->
## [0.10.0] - 2026-08-24

Engineering Kit 0.10.0 adds responsibility-specific canonical entrypoints, a bounded host lifecycle slice, and a thin read-only peer adapter verification entry.

### Added

- Adds skill-family-engineering-kit/quickstart-profile, /adoption, and /skill-naming canonical exports.
- Adds finite Profile alias resolution, independent manual probe facts for non-driver hosts, and explicit local install/update plans; uninstall remains a manual-recovery refusal.
- Adds `verifyHostPeers` as a thin wrapper over Harness peer verification; the Kit retains four top-level commands and does not write peer directories.

### Changed

- Keeps the historical Quickstart candidate export as a same-source migration alias and preserves the four-command Kit boundary.
- Compiles one canonical Quickstart and batch Schema set while mapping historical and canonical IDs to the same standalone validators.

### Upgrade Notes

Update all three exact pins to 0.10.0 and migrate imports and Schema IDs once to canonical identities. A later maturity-label promotion adds no separate Bundle rebuild requirement; package-identity, source-digest, and provenance changes continue to follow the existing projection contract.
<!-- release-skill:changelog:end version=0.10.0 locale=en -->


<!-- release-skill:changelog:start version=0.9.0 locale=en baseline=sha256:6419bbdc8d469e6dd7f9fda5995e5465cc6bf98724371f9f4aa9293a7e0d9f14 -->
## [0.9.0] - 2026-08-24

Engineering Kit 0.9.0 projects the stable filesystem schemas, bound-read Harness closure, and candidate ordered batch validation into the existing Quickstart Bundle.

### Added

- Projects the three stable filesystem schemas and two candidate batch schemas from Contracts authorities.
- Projects the stable bound-read entry and its exact native prebuild closure without adding a Kit command.

### Changed

- Keeps the four top-level Kit commands and Profile SPI candidate boundary unchanged.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.9.0 and rebuild managed Bundles. Batch validation is available only through the existing candidate Bundle and mechanisms CLI.
<!-- release-skill:changelog:end version=0.9.0 locale=en -->


<!-- release-skill:changelog:start version=0.8.4 locale=en baseline=sha256:0f6ad4e641ae6ef85ea323e458aa6263aa6d87280e704ac1324742f83016d779 -->
## [0.8.4] - 2026-08-24

Lockstep Foundation 0.8.4 update documents validated external source authority without changing Kit commands or Profile SPI.

### Changed

- Moves the package version to 0.8.4 together with Contracts and Harness.
- Documents that consumers validate a source-authority receipt through Contracts before passing the returned coordinates through the existing sourceRepository and sourceBaseCommit fields.
- Keeps the four stable top-level Kit commands, builder, Profile SPI, and public exports unchanged.

### Upgrade Notes

Pin all three Foundation packages to exactly 0.8.4. A provider Profile descriptor upgrading from 0.8.3 and Contracts 1.7.0 must mechanically update its base.contractsVersion field to 1.8.0. Existing functions and Schema shapes, Profile SPI v3, and the four Kit commands require no migration; source-authority consumers only add the Contracts validation step before invoking the existing builder surface.
<!-- release-skill:changelog:end version=0.8.4 locale=en -->


<!-- release-skill:changelog:start version=0.8.3 locale=en baseline=sha256:93875982c9f941309d63e40d5758b0fe7b20d74242f71934c3fd3cd90fe6ba52 -->
## [0.8.3] - 2026-08-23

Lockstep patch release whose managed Bundle carries the bounded Harness containment fix.

### Changed

- Moves the package version to 0.8.3 together with Contracts and Harness; the four stable top-level Kit commands and Profile SPI remain unchanged.
- Rebuilding a managed Bundle projects the updated Harness paths module, including its single ENOENT anchor recomputation and unchanged fail-closed boundaries.

### Upgrade Notes

Consumers must pin Contracts, Harness, and Engineering Kit to exactly 0.8.3 and rebuild the managed Bundle. No Kit API or Profile SPI migration is required.
<!-- release-skill:changelog:end version=0.8.3 locale=en -->


<!-- release-skill:changelog:start version=0.8.2 locale=en baseline=sha256:cebfcfd816f8fd5824135d2681f443e5b226d65096bb6f6a9360f6b3bba34fc1 -->
## [0.8.2] - 2026-08-23

Managed offline Bundles now carry the strict-read source required by the fixed candidate mechanism bridge.

### Added

- Projects strict-read.mjs into the managed Bundle and maps its closure, errors, and paths dependencies to sibling runtime modules.
- Records the real strict-read.mjs source in Foundation provenance and verifies the read-file-strict bridge in an offline runner.

### Changed

- Moves the package version to 0.8.2 together with Contracts and Harness; the four stable top-level Kit commands remain unchanged.

### Upgrade Notes

Consumers must pin Contracts, Harness, and Engineering Kit to exactly 0.8.2 and rebuild the managed Bundle. Existing Bundles do not gain read-file-strict by changing a worktree reference.
<!-- release-skill:changelog:end version=0.8.2 locale=en -->


<!-- release-skill:changelog:start version=0.8.1 locale=en baseline=sha256:e22f9a90f4275671e77a23aeee6ee036ab5c4c5a041a9ed9a144d055ce886da5 -->
## [0.8.1] - 2026-08-22

Engineering Kit now preserves its own package version when a host bundles it into a single-file adapter.

### Changed

- Moves Contracts, Harness, and Engineering Kit together to version 0.8.1; the Contracts 1.7.0 and Profile SPI v3 surfaces remain unchanged.

### Fixed

- Replaces the runtime import.meta.url package-manifest lookup with a static JSON import, so source and installed-package execution still read the Kit manifest while esbuild inlines the same version into a host bundle.
- Adds a regression test that bundles Engineering Kit as a third-party dependency into one host entry file, runs it outside the package tree, and verifies the reported version against the package manifest.

### Upgrade Notes

Host adapters that bundle Engineering Kit must pin 0.8.1. Source and ordinary installed-package consumers keep the existing API and require no migration.
<!-- release-skill:changelog:end version=0.8.1 locale=en -->


<!-- release-skill:changelog:start version=0.8.0 locale=en baseline=sha256:47377b52339e57d0087ffdff72ba04f88d8dd290f5a6e472fc67eb9a801007db -->
## [0.8.0] - 2026-08-21

Profile SPI v3 adds direct verification for scaffolded Project Profiles while descriptor verification remains stable.

### Added

- Adds verifyProjectProfile({ projectRoot, profileRelPath? }) for skill-family.project-profile declarations.
- Keeps verifyProfile descriptor-only and reuses Contracts-owned adoption and overrides field definitions.
- Adds SPE1008 PROJECT_PROFILE_INVALID; SPE1006 and SPE1007 retain their existing meanings.

### Upgrade Notes

Project-root consumers must pin engineering-kit 0.8.0 and call verifyProjectProfile. Descriptor consumers continue to call verifyProfile; 0.7.0 remains available.
<!-- release-skill:changelog:end version=0.8.0 locale=en -->


<!-- release-skill:changelog:start version=0.7.0 locale=en baseline=sha256:ed1c59e7cee6e7280d2569e554b07d3b3513f4f3318bf30e374e2d480320f2b7 -->
## [0.7.0] - 2026-08-21

This release exports the public canonical projection closure builder buildProjectionClosure (FG-4), so callers construct compileProjectionPlan-ready plan closures through one public entry instead of re-implementing the Kit-private ordering, serialization, and digest algorithms.

### Added

- Adds the public skill-family-engineering-kit/profile-spi subpath. It projects the three Profile SPI JSON resources together with the Contracts canonical profile-descriptor.schema.json, and exports schema loaders, verifyProfile, adoption-pin verification, and tightening-only override checks. The data-only verifier fails closed on missing pins and symlink/path escapes and never executes Profile entrypoints.
- Adds buildProjectionClosure - a pure public builder accepting an array of {path, sha256, mode} members (an explicit type file is also accepted) and returning the canonical plan closure {digestAlgorithm sha256, digest, resourceCount, resources} that compileProjectionPlan accepts verbatim as previousOwnedClosure or externalCandidateClosure; an empty array yields the legal empty closure.
- The builder shares one normalization and digest source of truth with the compiler closure re-verification - deterministic path.localeCompare ordering, duplicate-path and portable-collision refusal, and the sha256(JSON.stringify(normalizedResources)) byte contract; every refusal fails closed in the existing projection plan input invalid domain (SFC2004 invalid-manifest).

### Changed

- Keeps the compileProjectionPlan input contract unchanged and the four top-level commands (scaffold, adopt-plan, projection, check) unchanged; every 0.6.0 input still compiles to byte-identical plans. The package version moves in lockstep with the Foundation line while the contracts machine contract stays at 1.6.0.

### Upgrade Notes

Version 0.7.0 is the projection closure builder line. Callers that previously assembled plan closures locally must import buildProjectionClosure and pin exactly 0.7.0. A plan closure ({path, type, sha256, mode} members) is not the harness computeResourceClosure resource closure ({path, role, exists, sha256} members) - the two shapes and purposes differ and are not interchangeable.
<!-- release-skill:changelog:end version=0.7.0 locale=en -->


<!-- release-skill:changelog:start version=0.6.0 locale=en baseline=sha256:e84a44b51d513c123ce3c5e91c9e50374c6e899aa021adabe8e44c3ad86eb2b2 -->
## [0.6.0] - 2026-08-21

This release extends the check command with the entry contract gate and the controlled relock transaction sub-actions, adds external frozen authority projection bindings (FG-3), and carries the nine-class check diagnostics (audit remediation C2).

### Added

- Adds the check entries sub-action - runEntryContractCheck and checkEntriesAction run the shared entry contract gate (SFA-ENTRY-003/004/005/007 and SFA-CONTEXT-001/002) over skill-family.entry-contract.json and SKILL.md bytes; diagnosis only, zero writes.
- Adds the check relock sub-action - runRelock and relockAction are the one controlled exception to the no-write rule - a fail-closed transaction writing exactly the two contained state documents (.foundation/file-registry.json and skill-family.managed-file-lock.json), with drift validation before the first write and zero writes on any refusal.
- Adds external frozen authority projection bindings (FG-3) - PROJECTION_AUTHORITY_BINDING_KINDS freezes external-root and caller-bytes; external-root re-reads each authority source from a separate frozen directory through the strict no-follow reader, and caller-bytes binds caller-provided base64 authority bytes to declared sha256 digests with no authority filesystem access at all, keeping the target root free of forged local authority facts.

### Changed

- Extends check diagnostics to nine classes (adds version single-source consistency, public boundary validation, and platform subset declaration validation); COMMAND_SIDE_EFFECTS now documents the entries and relock sub-action semantics.
- Keeps the four top-level commands (scaffold, adopt-plan, projection, check) unchanged; entries and relock are check sub-actions, not new commands.

### Upgrade Notes

Version 0.6.0 is the Kit gate completion line. Projections whose authority does not live in the target root must declare an authorityBinding of kind external-root or caller-bytes and pin exactly 0.6.0.
<!-- release-skill:changelog:end version=0.6.0 locale=en -->


<!-- release-skill:changelog:start version=0.5.0 locale=en baseline=sha256:f83b9c3442e5391149531b198be25131cf45728ff945d4ffc531342996e4e6f3 -->
## [0.5.0] - 2026-08-16

This release keeps the stable four-command Kit surface unchanged and strengthens the offline-consumer verification gates to cover the complete third-party production closure of the three Foundation packages.

### Added

- Strengthens the offline-consumer verification gates: the third-party closure derivation in candidate-profile-bundle and tarball-source-binding tests is extended from a single-package closure to the complete production closure of the three Foundation packages (identity-deduplicated, npm: alias-aware, range-scoped override selectors, byte identity against the real store directory of pnpm), so the harness runtime-dependency review decision (FND-ADR-011) is continuously verified against the real installed bytes.

### Changed

- Keeps the stable scaffold, adopt-plan, projection, and check commands unchanged.
- Carries forward the 0.4.0 adoption CLI candidate and the Quickstart Profile v2 offline bundle; no Kit surface or candidate entry point is added or removed in 0.5.0.

### Upgrade Notes

Version 0.5.0 is released on npm and the public mirror. The Kit public surface is unchanged from 0.4.0; pin the package to exactly 0.5.0 for the new contract-spec 1.5.0 line.
<!-- release-skill:changelog:end version=0.5.0 locale=en -->


<!-- release-skill:changelog:start version=0.4.0 locale=en baseline=sha256:b75bcca6a62cddc63d0a8d88faf268415aec803bcf00e04aacd797907d1ea6e8 -->
## [0.4.0] - 2026-08-16

This release adds the candidate adoption CLI and adoption mechanisms to the Engineering Kit while preserving the stable four-command surface and the 0.3.0 offline bundle.

### Added

- Adds the adoption-cli candidate, a stdin/stdout CLI that assesses adoption bindings, legacy exit lists, and legacy references through the migration manifest, and verifies managed-bundle identity and harness surface inventory.
- Adds the adoption-mechanisms candidate module as the shared implementation behind the adoption CLI.

### Changed

- Keeps the stable scaffold, adopt-plan, projection, and check commands unchanged.
- Carries forward the 0.3.0 Quickstart Profile v2 offline bundle (standalone validators selected by schema $id, full provenance recording) and the candidate plugin skill naming checker.

### Upgrade Notes

Version 0.4.0 is released on npm and the public mirror. The adoption CLI is a candidate entry point; invoke it through its explicit candidate subpath and pin the package to exactly 0.4.0.
<!-- release-skill:changelog:end version=0.4.0 locale=en -->


<!-- release-skill:changelog:start version=0.3.0 locale=en baseline=sha256:4c017d6121ff888f90ad9a4ef958b4fee3e25c8d1b69be61cc1ba1f79d527163 -->
## [0.3.0] - 2026-08-12

This source candidate builds a deterministic Quickstart Profile v2 bundle that runs offline without Foundation packages, node_modules, or runtime Ajv.

### Added

- Accepts explicit consumer schema files and source identity, then generates standalone validators selected by schema $id.
- Records complete source and payload provenance, package-manager identity, and the licenses for third-party code that enters the bundle.
- Adds a candidate plugin skill naming checker (policy JSON plus build-time CLI) that scans a plugin skills root and reports per-rule PASS/FAIL for the prefixed-name, description-signal, and routing-scope rules.

### Changed

- Replaces the incompatible 0.2.1 dependency-closure bundle; consumers that still require v1 must remain pinned to exactly 0.2.1.
- Projects the Contracts and Harness runtime mechanically while preserving the stable four-command Kit surface.

### Upgrade Notes

Version 0.3.0 is a local, unpublished source candidate. Regenerate managed bundles from frozen inputs and pin the builder to exactly 0.3.0 when adopting v2.
<!-- release-skill:changelog:end version=0.3.0 locale=en -->


<!-- release-skill:changelog:start version=0.2.1 locale=en baseline=sha256:3457c97a9a2f25fd233a1947dcd9c88fb40279e90ae5b437bea1f7660ac6ce60 -->
## [0.2.1] - 2026-08-10

This release adds a candidate Quickstart Profile projection bundle while preserving the Kit's four-command boundary and adds bilingual package release documentation.

### Added

- Adds a candidate builder and CLI for a deterministic, self-contained Quickstart Profile projection bundle with source-closure and bundle digests.
- Adds complete English and Simplified Chinese package documentation, including an agent quick-reference section.

### Changed

- Manages the current README and CHANGELOG release sections from one bilingual, versioned notes source.
- Distributes the project NOTICE separately from the existing third-party notices and license closure.

### Upgrade Notes

The candidate bundle remains under the existing projection authorization boundary. It does not add a fifth top-level Kit command or replace THIRD_PARTY_NOTICES.
<!-- release-skill:changelog:end version=0.2.1 locale=en -->
