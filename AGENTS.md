# AGENTS.md — Universal Mod Manager (UMM)

> **Purpose:** Persistent repository instructions for OpenCode and any coding agent working in this repository.
>
> **Product:** Universal Mod Manager (UMM), a native Windows desktop application for managing game modifications.
>
> **Initial integration:** RimWorld.
>
> **Engineering principle:** Plan comprehensively, implement incrementally, and apply YAGNI. Build the smallest correct implementation that satisfies verified requirements while keeping real architectural boundaries clean.

---

## 1. Mission and product context

UMM is a local-first Windows desktop application written primarily in Rust. It provides a consistent place to discover games and mods, inspect metadata, maintain mod profiles, validate declared dependencies and ordering rules, install user-provided mods, apply configurations, and recover from failed configuration changes.

RimWorld is the first supported game. The long-term product may support other games, but the first release must be a genuinely useful RimWorld mod manager. Do not implement hypothetical support for other games before a second real integration demonstrates which abstractions are reusable.

### 1.1 Current project baseline

Treat the following as the current product decisions unless the user explicitly changes them:

- Target operating system: Windows x64.
- Primary implementation language: Rust.
- Desktop UI: Slint is the preferred candidate, subject to a documented licensing and technical decision before release.
- Application shape: local desktop application; no embedded browser is required.
- Architecture: modular monolith with clear domain, application, adapter, infrastructure, and presentation boundaries.
- Persistence: SQLite is the preferred local database.
- First game adapter: RimWorld.
- Initial RimWorld target: version 1.7, while detecting and recording the actual installed version rather than assuming every installation is 1.7.
- Initial input sources: local mod directories and ZIP archives; detect Steam Workshop content read-only.
- Initial profile behavior: maintain saved mod selections and ordering, then update RimWorld's active-mod configuration through a guarded, backed-up operation.
- Network repository integrations, cloud services, accounts, AI features, and third-party executable plugins are not MVP requirements.

**Project stage:** Phase 0 — requirements, research, and technical specification. Product implementation has not been authorized merely by the existence of this file. Work on the phase explicitly requested by the user. Do not silently advance to the next phase.

### 1.2 Product outcomes

The MVP should let a user:

1. Register and validate a RimWorld installation.
2. Discover game-provided, local, and Steam Workshop mods without modifying their contents.
3. Read and display mod metadata from `About/About.xml`.
4. Distinguish a mod's identity from each physical copy or source where it is installed.
5. Create, duplicate, rename, and delete profiles.
6. Select mods and arrange their load order in a profile.
7. Validate declared dependencies, ordering constraints, missing mods, and duplicate identities.
8. Import a local mod from a ZIP archive or folder into a UMM-managed location.
9. Apply a profile to RimWorld's user configuration only after validation and explicit user approval.
10. Back up, verify, and restore configuration changes safely.
11. Preserve existing game data, saves, unmanaged mods, and Steam-managed Workshop content.

A feature is not complete merely because a UI control exists. Its behavior, persistence, errors, and relevant tests must also work.

---

## 2. OpenCode operating instructions

This file is intended to be placed at the **root of the UMM repository** as `AGENTS.md`. OpenCode documents `AGENTS.md` as its persistent project-instruction mechanism. Keep repository-wide rules here; add a nested `AGENTS.md` only when a subdirectory genuinely needs additional local rules.

Official reference: <https://opencode.ai/docs/instructions>

### 2.1 Start every task by understanding the repository

Before editing:

1. Identify the repository root and inspect its current contents.
2. Read this `AGENTS.md` and any applicable nested `AGENTS.md` files.
3. Inspect `git status` and preserve all pre-existing user changes.
4. Read the relevant source files, tests, documentation, and manifests before changing them.
5. Identify the current project phase and the exact requested deliverable.
6. Check the installed Rust toolchain and existing Cargo configuration before proposing commands or dependencies.
7. Summarize the planned changes when the task is multi-step or affects architecture, persistence, configuration, or filesystem operations.

Do not assume the repository is empty, that a file is generated, or that a previous agent's work is disposable.

### 2.2 Work in bounded, reviewable changes

Use this workflow:

1. **Understand:** inspect relevant code and requirements.
2. **Plan:** identify the smallest complete change and its risks.
3. **Implement:** make focused changes; avoid unrelated cleanup.
4. **Verify:** run the most relevant formatter, linter, tests, and build checks available.
5. **Review:** inspect the diff for regressions, accidental scope growth, unsafe operations, and missing tests.
6. **Report:** state what changed, what was verified, what was not verified, and any remaining limitations.

Do not modify many unrelated subsystems in one change. Prefer small vertical slices that leave the application in a coherent state.

### 2.3 User authority and destructive actions

- The user owns product direction and scope. Ask only when an unresolved decision materially changes the implementation and cannot be safely deferred.
- Do not overwrite user work or discard uncommitted changes.
- Do not run `git reset --hard`, `git clean -fd`, destructive rebase commands, broad deletion commands, or equivalent destructive operations unless the user explicitly authorizes the exact action.
- Do not commit, push, publish, create releases, or modify remote repository settings unless explicitly requested.
- Do not modify a real RimWorld installation, its saves, its mods, or its configuration as part of ordinary development or automated tests.
- Never run the application with elevated privileges by default. Do not request administrator access merely to avoid designing correct path and permission handling.
- Do not delete, replace, or “clean up” files outside the repository without explicit authorization.
- Do not claim an operation succeeded until its result has been checked.

### 2.4 Be explicit about evidence

Never invent:

- API behavior, crate functions, command-line flags, XML fields, file paths, or game behavior;
- package versions or dependency compatibility;
- successful test results;
- the contents of a user's local RimWorld installation;
- the presence of Steam, a particular DLC, or a particular mod;
- whether a mod is compatible or safe merely because its metadata says so.

When behavior is version-sensitive or unfamiliar, inspect the installed crate documentation, official documentation, source code, or a controlled fixture. Record the source and date in project research notes when it affects an architectural decision.

Separate these statements in reports and documentation:

- **Verified:** demonstrated by source, tests, or a controlled run.
- **Documented:** stated by an authoritative or recognized reference.
- **Observed:** seen in a particular installation or fixture.
- **Assumed / pending verification:** not yet demonstrated.

Do not turn an assumption into a requirement without documenting why.

---

## 3. Phase governance

The project is divided into explicit phases. Each phase has a bounded objective, deliverables, and exit criteria. Implement only the phase the user has asked to work on.

### Phase 0 — Requirements and technical specification

**Objective:** Establish a verified RimWorld-first product specification before product implementation.

Expected deliverables:

- `docs/product/PRD.md`
- `docs/product/SRS.md`
- `docs/product/SCOPE.md`
- `docs/architecture/OVERVIEW.md`
- `docs/architecture/DOMAIN_MODEL.md`
- `docs/architecture/DATA_FLOW.md`
- `docs/architecture/ADR/`
- `docs/integrations/rimworld/RESEARCH.md`
- `docs/integrations/rimworld/SPECIFICATION.md`
- `docs/integrations/rimworld/METADATA.md`
- `docs/integrations/rimworld/CONFIGURATION.md`
- `docs/integrations/rimworld/COMPATIBILITY.md`
- `docs/testing/TEST_PLAN.md`
- `docs/testing/ACCEPTANCE_CRITERIA.md`
- `docs/security/THREAT_MODEL.md`

The exact file list may be consolidated when that avoids duplicate or empty documents. Do not create documents only to satisfy a directory diagram.

Phase 0 must resolve or explicitly defer:

1. Actual RimWorld installation layout and version detection.
2. Local Mods and Steam Workshop discovery rules.
3. `About.xml` metadata fields and version-specific variants.
4. `ModsConfig.xml` location, structure, update semantics, and preservation behavior.
5. How Core and official DLC entries are represented and protected.
6. Mod identity versus physical mod instances and source ownership.
7. Profile representation and load-order validation rules.
8. Safe local-mod import and ownership boundaries.
9. Database entities and initial schema requirements.
10. Slint licensing and distribution obligations.
11. XML parsing and lossless-enough configuration editing strategy.
12. Acceptance tests using synthetic fixtures and a real installation when available.

Do not claim the real-installation verification items are complete unless a real compatible installation was inspected and the evidence is recorded. If no installation is available, document the limitation and provide a precise test procedure; do not fabricate observations.

**Phase 0 exit gate:** product scope, requirements, architecture decisions, threat model, and acceptance criteria are documented; provisional decisions are labelled; game-specific unknowns are either verified or explicitly listed as blockers/deferred items.

### Phase 1 — Project foundation

**Objective:** Establish a compiling Windows desktop Rust application and a minimal UI shell.

Expected work:

- Initialize the Cargo project and toolchain configuration.
- Establish the smallest maintainable source layout.
- Resolve the Slint licensing decision and record it in an ADR.
- Build a minimal Slint window and navigation shell.
- Configure formatting, Clippy, logging, and basic error reporting.
- Add a small smoke test or build verification.

Do not implement mod discovery, the database, downloads, or profile management in Phase 1 unless specifically needed for a minimal shell demonstration.

**Phase 1 exit gate:** the app builds and launches on the supported Windows target; formatting and lint checks pass; application startup errors are visible; no business logic is embedded in the UI.

### Phase 2 — Domain model and persistence

**Objective:** Implement the minimum domain concepts and persistent storage needed by the requirements.

Expected work:

- Define strongly typed identifiers and domain entities.
- Implement SQLite initialization and schema migrations.
- Add repositories for the entities currently required.
- Enforce foreign keys and meaningful uniqueness constraints.
- Test persistence and migration behavior.

Do not create tables for hypothetical features. Do not add an ORM or database abstraction framework without a demonstrated requirement.

**Phase 2 exit gate:** domain behavior is unit-tested; database CRUD and migration tests pass; records survive restart; invalid relationships are rejected.

### Phase 3 — Game registry and RimWorld adapter foundation

**Objective:** Detect and inspect a RimWorld installation without modifying it.

Expected work:

- Register a game installation manually.
- Validate the selected directory and executable.
- Detect and record the actual game version.
- Resolve the relevant user configuration directory or allow manual selection.
- Discover game-provided, local, and Workshop mod locations.
- Parse metadata and build a read-only mod catalog.

**Phase 3 exit gate:** a supported RimWorld installation can be registered and inspected; scanning does not modify game files, mod files, or user configuration.

### Phase 4 — Mod ingestion and storage

**Objective:** Safely import local ZIP archives and folders into UMM-managed storage and, when explicitly requested, install them in the game's local Mods directory.

Expected work:

- Validate archive structure and metadata.
- Apply extraction limits and path safety checks.
- Stage extraction outside the final destination.
- Calculate and store content hashes.
- Detect duplicate package identities and source collisions.
- Record UMM ownership for managed installations.

**Phase 4 exit gate:** valid test mods import successfully; malformed and unsafe archives are rejected; failed imports leave no partial final installation; unmanaged content is never removed.

### Phase 5 — Profiles and mod management

**Objective:** Manage independent saved mod configurations.

Expected work:

- Create, rename, duplicate, and delete profiles.
- Add and remove mod instances from profiles.
- Enable and disable profile entries.
- Persist ordering where the game supports it.
- Preserve missing entries so profiles do not silently lose intent.
- Validate declared dependencies and ordering constraints.

**Phase 5 exit gate:** multiple profiles persist independently and validation produces explainable results.

### Phase 6 — Configuration application and recovery

**Objective:** Safely apply a selected profile to RimWorld's user configuration.

Expected work:

- Detect whether the target RimWorld installation is running.
- Detect external configuration changes since the last read.
- Preview the planned change.
- Require explicit user approval.
- Preserve existing configuration data not owned by UMM.
- Back up before writing.
- Write using a tested Windows-safe replacement strategy.
- Verify the result and maintain an operation record.
- Restore the previous state after a failure.

**Phase 6 exit gate:** tests prove configuration application, conflict detection, rollback, and restart recovery. Never claim filesystem-level atomicity or crash safety without Windows-specific tests.

### Phase 7 — MVP integration and release

**Objective:** Deliver the complete usable RimWorld-first Windows MVP.

Expected work:

- Connect the UI to application use cases.
- Add progress, errors, empty states, and confirmation flows.
- Complete integration and end-to-end tests.
- Validate installation packaging and runtime dependencies.
- Document installation, supported behavior, limitations, and recovery.

**Phase 7 exit gate:** the MVP workflows work end-to-end on a controlled RimWorld installation and the release package passes the documented verification checklist.

### Post-MVP phases

Potential future work includes repository integrations, Steam Workshop subscription management, more game adapters, profile export/import, advanced load-order tooling, mod collections, and third-party adapter SDKs. None of these is authorized by default. Require a concrete user need and a scope decision before implementation.

---

## 4. YAGNI and scope-control rules

YAGNI is mandatory. Prefer the simplest implementation that meets a verified current requirement.

### 4.1 Do not build these prematurely

Unless the user explicitly changes scope and the need is documented, do not implement:

- microservices or a client/server architecture;
- cloud accounts, synchronization, telemetry, or remote databases;
- a web frontend, embedded browser, or REST API;
- a marketplace or mod-hosting service;
- Nexus Mods, Steam Workshop download, or other network repository clients in the MVP;
- automatic mod updates;
- a universal dependency solver or universal load-order optimizer;
- AI features or automatic compatibility predictions;
- a third-party plugin SDK or arbitrary native DLL loading;
- cross-platform abstractions for Linux or macOS;
- a general-purpose workflow engine;
- an event bus when ordinary function calls and a small progress channel suffice;
- a dependency-injection framework;
- a large collection of generic traits with only one implementation;
- multiple Cargo crates solely to make the tree look architecturally sophisticated;
- custom caching, indexing, or performance optimizations without measurement;
- per-profile copies of every mod archive or directory.

### 4.2 Generalize only from evidence

- Build one correct RimWorld adapter first.
- Keep game-specific rules inside the adapter.
- Keep genuinely shared concepts in the domain/application layers.
- Do not create a universal interface for behavior that has only one concrete use and no demonstrated variation.
- When a second game is introduced, compare its real needs with RimWorld before extracting a shared abstraction.
- Prefer explicit capabilities over pretending every game supports every feature.

### 4.3 No speculative placeholders

Do not add empty modules, unused traits, unimplemented feature flags, dummy database tables, placeholder services, or TODO scaffolding for hypothetical future systems. A TODO must describe a real known limitation or a deliberately deferred requirement, preferably with a linked issue or specification ID.

### 4.4 Simplicity does not excuse unsafe behavior

YAGNI never permits skipping:

- archive path validation;
- backup and recovery for destructive configuration changes;
- protection of unmanaged and Steam-owned files;
- input validation;
- error handling;
- tests for destructive or security-sensitive behavior;
- preservation of user data;
- checking for concurrent game or external configuration changes.

These are foundational requirements, not optional future features.

---

## 5. Architecture and dependency boundaries

Use a modular monolith. A single Cargo package with internal Rust modules is the default starting point. Split into workspace crates only when there is a concrete reason such as independent reuse, a meaningful compile boundary, or a clear dependency-isolation benefit.

### 5.1 Logical layers

#### Domain

Owns pure product concepts and rules:

- game identity and installation identity;
- mod identity and mod instance/source identity;
- mod metadata and supported-version declarations;
- profiles and profile entries;
- dependency and ordering declarations;
- validation issues;
- configuration snapshots and operation state where these are domain concepts.

Domain code must not depend on Slint, SQLite, Windows APIs, Steam APIs, or a particular filesystem layout.

#### Application

Owns user-facing use cases and orchestration, such as:

- register game;
- scan game mods;
- refresh catalog;
- import local mod;
- create or update profile;
- validate profile;
- preview profile application;
- apply profile;
- restore configuration backup.

Application code coordinates domain behavior and ports. It should not contain Slint widget logic or low-level archive extraction code.

#### Game adapters

The RimWorld adapter owns RimWorld-specific knowledge:

- expected game layout and version detection;
- local and Workshop mod discovery rules;
- `About.xml` parsing and normalization;
- RimWorld-specific dependency and ordering metadata;
- `ModsConfig.xml` mapping and update rules;
- Core and DLC handling;
- game-running checks associated with a registered installation.

Do not put RimWorld package IDs, XML tags, or path conventions in generic application services unless they are represented as adapter-provided data.

#### Infrastructure

Owns technical details:

- SQLite implementation;
- filesystem operations;
- archive extraction;
- hashing;
- backups;
- logging;
- Windows process and file APIs.

#### Presentation

Owns Slint screens, components, view state, and user interaction. It invokes application use cases and displays results. It must not directly edit `ModsConfig.xml`, execute SQL, or extract ZIP files.

### 5.2 Dependency direction

The intended dependency direction is:

`Presentation -> Application -> Domain`

`Infrastructure -> Application ports / Domain`

`RimWorld adapter -> Domain and relevant application contracts`

The composition root wires concrete implementations together. Avoid circular module dependencies. Domain must remain the innermost layer.

### 5.3 Application boundaries

- Use typed command/query inputs and typed results where they clarify behavior.
- Return structured errors; do not use strings as the only error contract.
- Keep UI state separate from persisted domain state.
- Use ordinary application services before introducing complex mediator/CQRS frameworks.
- Keep progress reporting simple: a task identifier and bounded progress/event channel are sufficient initially.
- Avoid global mutable application state.

### 5.4 Game adapter design

The adapter contract should be derived from Phase 3's actual operations. Do not copy a speculative universal trait signature into the code without checking the required use cases.

The first adapter needs to support, as required by the phase:

- identify the game;
- detect or validate an installation;
- inspect game version and relevant paths;
- enumerate mod sources;
- read mod metadata;
- read active configuration;
- validate a profile against the selected installation;
- produce a safe, reviewable configuration update plan.

Represent capabilities explicitly when useful. Do not add a capability flag for every theoretical feature. A capability should correspond to a user-visible operation or a real game difference.

### 5.5 Mod identity versus mod instance

This distinction is mandatory throughout the design:

- **Mod identity:** the logical mod, typically identified in RimWorld by its declared `packageId`.
- **Mod instance/source:** one physical copy of that mod, such as a Workshop folder, manually installed folder, or UMM-managed installation.
- **Artifact:** an imported/archive package, with its own content hash and storage location.
- **Profile entry:** a reference to the specific mod instance chosen for a profile, plus enabled state and order.

Do not key every physical mod folder solely by `packageId`. Different sources may contain duplicate package IDs or different versions. Detect collisions and make the choice visible to the user.

---

## 6. RimWorld integration rules

RimWorld-specific behavior must be based on the actual supported game version and verified fixtures. Community documentation is useful but is not a substitute for controlled tests.

### 6.1 Version awareness

- The initial target is RimWorld 1.7 as of the current project baseline.
- Detect the actual version of every registered installation.
- Do not assume every user has 1.7 or that future versions preserve all behavior.
- Keep version-sensitive logic in the RimWorld adapter.
- Do not make assumptions based on Unity internals. RimWorld 1.7 moved to Ludeon's Waylith engine; filesystem/configuration integration should avoid unnecessary engine coupling.
- Treat official release notes as version-specific evidence, not a guarantee that every third-party mod works.

Useful reference: <https://ludeon.com/blog/2026/12/update-1-7-is-out-now/>

### 6.2 Known directory conventions to verify

Commonly documented locations include:

- Game-local mods: `<RimWorld installation>/Mods/`
- Core content: commonly under `<RimWorld installation>/Data/Core/`
- Steam Workshop content: `<Steam library>/steamapps/workshop/content/294100/<published-file-id>/`
- User configuration: commonly under the Windows LocalLow Ludeon/RimWorld user-data directory, with `Config/ModsConfig.xml` below it.

These are discovery candidates, not hardcoded universal truths. Steam can use multiple libraries and drives. Standalone or custom installations may differ. Verify the real layout for the target game version and allow the user to select or correct paths when automatic detection is uncertain.

RimWorld Steam App ID: `294100`.

Useful references:

- <https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_Folder_Structure>
- <https://rimworldwiki.com/wiki/Modding_Tutorials/About.xml>
- <https://store.steampowered.com/app/294100/RimWorld/>

### 6.3 `About/About.xml`

- A standard RimWorld mod commonly contains `About/About.xml`.
- The `About` directory name is case-sensitive on the mod format's documented convention; do not assume Windows filesystem case-insensitivity makes misspelled metadata paths valid.
- Parse XML safely; do not execute content or load assemblies.
- Extract fields only when they are present and well-formed.
- Treat `packageId` as the logical identity when present.
- Preserve the original spelling/value for display and diagnostics; maintain a separately normalized comparison key.
- Confirm the game's matching/case behavior with references and tests before relying on a normalization rule.
- Handle absent, malformed, partial, duplicate, and version-specific metadata without crashing the scan.
- Unknown XML elements must not cause a parser failure merely because UMM does not understand them.
- Do not infer compatibility from folder names, author names, or descriptions.

Potential metadata includes display name, package ID, authors, description, declared supported game versions, mod version, dependencies, load-before/load-after constraints, forced ordering constraints, incompatibility declarations, URLs, and Workshop identifiers. The actual supported fields and version-specific shapes must be defined by fixtures and research, not by an unchecked assumption that every mod uses every field.

### 6.4 Dependency and load-order validation

Keep these concepts separate:

- required dependency;
- optional/conditional dependency, if the schema actually represents it;
- ordinary before/after ordering hint;
- forced before/after ordering constraint;
- declared incompatibility;
- observed missing mod;
- duplicate package identity.

MVP validation should:

1. Identify missing declared required dependencies.
2. Identify declared ordering constraints violated by the selected order.
3. Identify declared incompatibilities when both sides are selected.
4. Explain the affected mods and the source of the rule.
5. Preserve the user's order unless the user explicitly chooses a reorder action.
6. Distinguish a warning from a proven incompatibility.

Do not claim that two mods are compatible merely because no incompatibility is declared. Do not build an advanced universal optimizer in the MVP. If cycle detection is implemented, keep it deterministic and test it with small fixture graphs.

### 6.5 Core and official DLC

- Core and official DLC are game-provided entries, not ordinary user-installed mods.
- Do not offer to uninstall, move, or delete Core/DLC files.
- Preserve the `knownExpansions` data found in the real configuration.
- Determine the exact active-mod ordering and required fixed entries from a real supported installation and documented behavior.
- Do not fabricate DLC identifiers or assume the user owns every expansion.
- Profile UI may show these entries as fixed/locked when needed, but avoid duplicating game-owned content in UMM storage.

### 6.6 `ModsConfig.xml`

`ModsConfig.xml` is the active-mod configuration used by RimWorld. Commonly observed elements include a game version, an ordered active-mod list, and known expansions. The exact schema and any additional fields must be checked against fixtures from the target game version.

Rules:

- Discover the configuration path; do not assume the default path is always correct.
- Permit manual selection/correction when discovery is ambiguous.
- Parse without losing unrecognized elements or attributes.
- Modify only the data UMM owns/has been asked to change.
- Preserve `knownExpansions` and all unrelated configuration data.
- Preserve active mod order exactly as represented by the selected profile plus the game-required fixed entries established by research.
- Do not rewrite or normalize the entire XML document unnecessarily.
- Do not write while the target RimWorld process is running.
- Detect external modifications between read/preview and apply.
- Back up before a write.
- Use a Windows-tested safe replacement strategy and verify the resulting file.
- If preservation cannot be guaranteed, refuse the update and explain why rather than silently discarding data.

A parser/writer must pass round-trip tests containing unknown elements, attributes, whitespace/encoding cases that matter to the selected implementation, duplicate entries, and the known fields. Choose the XML crate only after a small proof of concept confirms the required preservation behavior.

### 6.7 Steam Workshop ownership

Steam Workshop files are Steam-managed content.

- Discover Workshop content read-only in the MVP.
- Do not move, rename, overwrite, or delete Workshop files.
- Do not implement subscription or download operations in the MVP.
- Treat missing Workshop folders as missing profile entries, not as permission to erase profile intent.
- If a Workshop item contains malformed or missing metadata, report it and continue scanning other items.
- Never assume the default Steam library is the only library.

### 6.8 Local unmanaged versus UMM-managed mods

Every source must have an explicit ownership classification, at minimum:

- game-provided;
- Steam Workshop (read-only);
- local unmanaged (read-only);
- UMM-managed (writable only through UMM's guarded operations).

UMM must never silently claim ownership of a pre-existing local mod.

For local imports:

- Stage before installation.
- Choose a destination layout only after testing that RimWorld discovers it correctly.
- Use a deterministic collision-safe folder name, but do not treat the folder name as mod identity.
- Record the installation path and ownership evidence in UMM's database/manifest.
- Do not delete a managed directory if ownership cannot be established confidently.
- Before uninstall, verify the target is within the registered game's local Mods directory and matches the expected managed identity/record.
- If the managed folder has been modified externally, show the difference or refuse automatic deletion; do not destroy the user's changes.

Do not create a nested `Mods/UMM/<mod>` hierarchy until it has been proven that the target RimWorld version discovers mods at that depth. A direct child folder under `Mods` is the safe documented convention to validate.

---

## 7. Filesystem and archive safety

Filesystem operations and archive imports are security-sensitive. Treat every user-selected path and imported archive as untrusted input.

### 7.1 Path handling

- Use `Path`, `PathBuf`, and `OsString`; do not manipulate Windows paths using ad hoc string concatenation.
- Do not assume paths are UTF-8.
- Handle drive letters, UNC paths, Unicode names, spaces, and long paths where supported.
- Compare path components/canonicalized locations; never use naive string-prefix checks to prove a target is inside an allowed directory.
- Account for symlinks, junctions, and Windows reparse points when validating containment.
- Consider that a destination may not exist yet; validate the nearest existing parent and re-check before commit.
- Never follow archive-provided links outside the staging root.
- Never write to a game path until the adapter and application layer have validated the target.

### 7.2 ZIP and folder import

The import pipeline should be staged:

1. Identify the input source.
2. Inspect the archive/directory structure.
3. Enforce file-count, path-length, and expanded-size limits.
4. Reject absolute paths, parent traversal, unsafe links, and ambiguous duplicate targets.
5. Locate a valid mod root containing the expected metadata.
6. Parse and validate metadata.
7. Extract/copy into a UMM staging directory.
8. Verify expected files and metadata.
9. Move into the final managed location using a tested operation.
10. Record ownership and result.

Requirements:

- Enforce configurable, documented resource limits to reduce archive-bomb risk.
- Stream large files rather than loading entire archives into memory.
- Reject or safely handle symlinks and reparse-like archive entries; default to rejecting links unless a narrowly defined safe policy is proven.
- Reject traversal even when the final normalized path appears harmless after string cleanup.
- Never overwrite an unmanaged or Workshop destination.
- Avoid following a link that was introduced after initial validation; revalidate the destination at commit time.
- Clean up staging data after failure without touching user data.
- Keep import operations idempotent where practical.

### 7.3 Hashing and storage

- Use a well-supported cryptographic hash (SHA-256 is the initial choice) for artifact integrity and content identity.
- A hash does not prove a mod is trustworthy or safe.
- Preserve original import archives when feasible; do not mutate a user's source archive.
- Do not duplicate identical archives unnecessarily.
- Do not assume two different hashes imply different logical mods, or that the same `packageId` implies identical content.
- Record which artifact and physical instance a profile references.

### 7.4 Backups and deletion

- Back up before any operation that changes the active game configuration or removes a UMM-managed installation.
- Never back up or restore a whole game directory when only a small configuration file is affected.
- Never delete a file merely because it is absent from the current profile unless the specific operation has explicit, verified ownership and deletion semantics.
- Retain enough metadata to explain what changed and how to recover.
- Do not promise perfect rollback after external modification; detect and report conflicts.

---

## 8. Configuration transaction and recovery rules

Applying a profile is a user-visible, potentially destructive operation. Treat it as a small transaction with a durable operation record.

### 8.1 Apply preconditions

Before applying a profile:

1. Confirm the target game installation is still valid.
2. Confirm the selected configuration path belongs to that target.
3. Confirm the target RimWorld process is not running. Match the process to the registered installation where possible; do not rely only on a process name if multiple installations could exist.
4. Re-read the current configuration.
5. Compare its fingerprint with the version used for preview/validation.
6. If it changed externally, stop and ask the user to refresh/reconcile.
7. Validate all selected mod references and required dependencies.
8. Produce an understandable preview of additions, removals, and order changes.
9. Require explicit user confirmation.

### 8.2 Apply steps

The exact implementation is decided during Phase 6, but it must provide these observable guarantees:

1. Persist an operation record before mutation begins.
2. Capture the original configuration bytes and a backup with a unique operation identifier.
3. Prepare the new configuration in a temporary file on the same volume/directory when required by the chosen replacement strategy.
4. Flush/close the prepared file and validate it by parsing it again.
5. Re-check the target and external-change fingerprint immediately before replacement.
6. Replace the destination using a Windows-tested strategy.
7. Re-open and verify the written configuration.
8. Mark the operation complete only after verification.
9. If an error occurs, restore the original bytes using a separately tested recovery path.
10. If rollback itself fails, mark the operation as requiring recovery and show the exact backup location and manual recovery instructions.

Do not call an operation “atomic” merely because it writes a temporary file first. Verify Windows replacement semantics, file locks, antivirus interference, and failure cases on the supported target.

### 8.3 Restart recovery

On startup, inspect incomplete operations. Reconcile the database, backup, temporary files, and current configuration. Do not automatically overwrite a newer external configuration. Present a safe recovery choice when the current state is ambiguous.

### 8.4 Cancellation

- Cancellation is allowed before the irreversible replacement step.
- Once replacement begins, finish or roll back to a known state; do not abandon a half-completed operation.
- UI cancellation must communicate whether the operation stopped, rolled back, or needs manual recovery.

---

## 9. Database and persistence rules

SQLite is the default local database. `rusqlite` is the preferred first implementation unless a concrete requirement justifies a different choice.

### 9.1 Data-model rules

- Use stable internal IDs for game targets, mod identities, mod instances, profiles, and operations.
- Keep `packageId` separate from UMM's internal primary key.
- Keep mod identity separate from physical source/installation.
- Keep profile entries associated with the selected mod instance/source, not only a display name.
- Preserve missing profile references so profiles can recover when a mod is reinstalled.
- Keep user-facing order explicit and deterministic.
- Store timestamps in a consistent documented format, preferably UTC.
- Store filesystem paths in a form that round-trips on Windows; do not assume UTF-8 for OS paths.

### 9.2 SQLite rules

- Enable and verify foreign-key enforcement.
- Use parameterized queries exclusively; never concatenate user-controlled values into SQL.
- Use transactions for multi-row state changes.
- Add schema migrations from the beginning.
- Test migrations against both a fresh database and a previous schema version.
- Avoid storing large archive bytes in SQLite; store files in the filesystem and persist metadata/references.
- Do not create a table for every theoretical future feature.
- Define uniqueness constraints based on actual identity semantics; do not make `packageId` globally unique if multiple physical copies must be represented.
- Use WAL mode only if its benefits and Windows file-handling implications are understood and tested; do not enable it by habit.

### 9.3 Data integrity

If the database and filesystem disagree, do not guess. Reconcile using verified manifests, hashes, and paths; otherwise preserve files and report the inconsistency. The database is not sufficient proof of ownership if the referenced directory no longer matches.

---

## 10. Rust coding standards

Write idiomatic, readable, maintainable Rust. Prefer clear types and explicit errors over cleverness.

### 10.1 General rules

- Use the stable Rust toolchain unless a specific feature requires otherwise and the user approves.
- Keep production code safe Rust by default.
- Minimize `unsafe`. Any required `unsafe` block must be narrowly scoped, justified with a safety comment, and covered by tests where practical.
- Use `Result` for recoverable failures. Do not use `unwrap()` or `expect()` in normal production paths.
- `unwrap()`/`expect()` may be used in tests or where an invariant is truly impossible to violate; explain unusual cases.
- Do not silence errors with `.ok()`, ignored results, empty fallback values, or broad `catch`-style logic.
- Avoid unexplained magic numbers and strings. Use named constants for real product policy.
- Prefer small functions with one clear responsibility.
- Avoid premature generic abstractions and overuse of traits.
- Use newtypes for IDs and semantically distinct values when they prevent real mistakes.
- Derive traits deliberately; do not derive serialization for every domain type by default.
- Keep public APIs small and documented.
- Avoid `clone()` as a blanket borrow-checker workaround; understand ownership and borrowing first.
- Avoid global mutable state and hidden side effects.

### 10.2 Errors

- Use `thiserror` for typed errors when appropriate.
- Define errors at meaningful boundaries (domain, application, infrastructure, adapter).
- Preserve error sources when wrapping errors.
- Include relevant context such as game target, path, operation ID, or mod identity, while avoiding sensitive data.
- Distinguish validation issues from operational failures.
- Do not expose raw internal errors as the only user-facing message; map them to an actionable explanation while retaining diagnostic context in logs.

### 10.3 Serialization and XML

- Use Serde only where serialization is required.
- Do not serialize domain objects merely because it is convenient; define stable persistence or interchange representations when necessary.
- Do not parse XML with regular expressions.
- Handle XML namespaces/encoding/unknown elements according to the actual format and chosen crate's capabilities.
- Keep parser tests built from representative and adversarial fixtures.

### 10.4 Dependencies

Before adding a crate:

1. Confirm it solves a current requirement.
2. Check maintenance status, license, compatibility with the toolchain, and Windows support.
3. Prefer a small, established dependency over a large framework when both suffice.
4. Check whether the standard library or an existing dependency already provides the needed capability.
5. Add only the required features.
6. Record a new architectural dependency decision when it materially affects the design.

Do not add Tokio, Reqwest, a plugin runtime, an ORM, a dependency-injection framework, or a general event bus before a requirement justifies it. The MVP can use background worker threads and bounded channels for local filesystem operations. Introduce an async runtime when real asynchronous network or concurrency requirements appear.

### 10.5 Formatting and linting

Use `rustfmt` and Clippy. Do not add broad lint suppressions to make a build pass. Resolve warnings where practical; when a lint is intentionally suppressed, keep the suppression narrow and explain why.

---

## 11. Slint and presentation rules

Slint is the preferred UI candidate, not an irrevocable licensing decision.

Official references:

- <https://slint.dev/>
- <https://slint.dev/faqs>
- <https://docs.slint.dev/latest/>

### 11.1 Licensing gate

Before adopting Slint for a distributable build:

- Determine whether the project will be GPL-compatible open source or use Slint's royalty-free/community or commercial licensing option.
- Read the current license terms rather than relying on memory.
- Record the selected license and any required attribution in an ADR.
- If project constraints require exclusively permissive MIT/Apache GUI dependencies, reassess the GUI framework instead of ignoring Slint's license conditions.

### 11.2 UI responsibilities

- Use Slint for presentation and user interaction only.
- Keep business rules in Rust application/domain modules.
- Keep database and filesystem access out of `.slint` files.
- Do not block the UI thread with directory scans, hashing, archive extraction, database work, or configuration writes.
- Keep view state separate from domain entities.
- Return operation progress/results to the UI through a small, explicit communication mechanism compatible with Slint's event loop.
- Keep UI components reusable only when there is real reuse.
- Follow accessible naming, keyboard navigation, readable status messages, and clear destructive-action confirmation.

### 11.3 “Native” terminology

The product requirement is a native desktop application without an embedded browser. Slint renders its own UI; do not claim that every widget is a standard Win32 control. Use accurate language in documentation and marketing.

### 11.4 UI behavior

- Destructive or configuration-changing actions need clear confirmation and a preview where appropriate.
- Progress must represent real work, not fabricated percentage values.
- Long operations need a visible status and meaningful error state.
- Empty states should explain the next valid action.
- Do not hide validation warnings or silently auto-correct the user's profile.
- Do not use color as the only indication of status.

---

## 12. Windows-specific engineering rules

Windows x64 is the only MVP target. Keep platform-specific code isolated so it does not leak through the domain model.

### 12.1 Toolchain and target

- Prefer the stable MSVC toolchain and the appropriate Windows x64 target for release builds.
- Inspect the installed toolchain before writing setup instructions.
- Do not assume Visual Studio Build Tools are installed; document actual prerequisites when needed.
- Verify debug and release builds on Windows.

### 12.2 Paths and permissions

- Handle Unicode paths, drive letters, UNC paths, and non-UTF-8 OS strings correctly.
- Do not require administrator privileges for normal operation.
- Explain access-denied errors and identify the specific operation/path.
- Do not weaken filesystem permissions to make an operation succeed.
- Do not use broad elevated execution as a workaround.

### 12.3 Process detection

- Detect the target RimWorld process before applying configuration changes.
- Prefer matching the actual executable path to the registered game installation when possible.
- Handle multiple installations and multiple running instances.
- If the process cannot be attributed confidently, fail safely and explain that the game may need to be closed.
- Keep process enumeration behind a Windows infrastructure interface.

### 12.4 File replacement

Windows replacement, sharing, and file-locking semantics differ from Unix assumptions. Verify the chosen implementation on Windows. Do not assume that `std::fs::rename` has POSIX replacement semantics for an existing destination. Keep platform-specific replacement code isolated and tested.

### 12.5 Distribution

Packaging, app metadata, icons, runtime dependencies, signing, installer generation, and auto-update are separate tasks. The MVP needs a working portable or installer package, not an elaborate update infrastructure. Do not add auto-update until explicitly scoped.

---

## 13. Concurrency and responsiveness

The UI must remain responsive during scanning and file operations.

- Use background worker threads for long-running local operations in the MVP.
- Use bounded channels or another bounded progress mechanism to avoid unbounded event growth.
- Send concise progress events; do not emit an event per byte or every filesystem syscall.
- Ensure only the UI thread updates Slint-owned state.
- Support cancellation only where the operation can stop safely.
- Treat deployment/configuration replacement as a critical section with explicit state transitions.
- Avoid parallel operations that can mutate the same game target, managed mod directory, or configuration file simultaneously.
- Use per-target operation locking or another simple explicit serialization mechanism where needed.
- Do not introduce Tokio solely because it is popular. Re-evaluate it when network downloads or measured concurrency needs justify it.

---

## 14. Testing standards

Tests are required for behavior, not merely for line coverage. Prefer deterministic tests using synthetic fixtures and temporary directories.

### 14.1 Test layers

- **Unit tests:** domain normalization, validation, profile behavior, metadata mapping.
- **Parser tests:** valid, missing, malformed, partial, version-specific, and unknown XML fields.
- **Infrastructure tests:** SQLite repositories, migrations, path validation, hashing, archive extraction.
- **Adapter tests:** installation discovery, source classification, `About.xml`, and `ModsConfig.xml` behavior.
- **Failure-injection tests:** interrupted extraction, failed replacement, disk/full or permission-like errors where practical, and rollback failures.
- **UI tests:** critical user interactions and error states where supported by the chosen toolkit.
- **End-to-end tests:** register game, scan mods, build profile, validate, apply to a controlled target, and restore.

### 14.2 Fixture policy

- Use synthetic test directories; never depend on a developer's real game installation for routine automated tests.
- Do not redistribute third-party mod content in the repository without permission.
- Create small, representative synthetic metadata and archive fixtures.
- Include hostile ZIP fixtures for path traversal, absolute paths, duplicate destinations, oversized expansion, and unsafe links.
- Include XML fixtures with unknown elements and attributes to test preservation.
- Include duplicate package IDs from different source locations.
- Include profiles referencing a mod that has been removed or moved.

### 14.3 Test invariants

At minimum, test these invariants:

1. Scanning does not mutate source mod directories.
2. Workshop content is never modified or deleted by MVP operations.
3. Unmanaged local mods are never deleted by UMM.
4. Import cannot write outside staging or the approved managed Mods location.
5. A duplicate `packageId` is visible and never silently merged.
6. A missing mod does not silently disappear from a saved profile.
7. `knownExpansions` and unknown configuration data are preserved when applying a profile.
8. Applying a profile while the game is running is refused.
9. An external config change is detected before overwrite.
10. Failed configuration application restores the previous state or records a recoverable failure.
11. A crash/incomplete operation is detected on next startup.
12. The UI does not block during long-running operations.

### 14.4 Real-installation tests

Real RimWorld integration tests are manual/controlled acceptance tests, not ordinary CI tests. Run them only when the user has provided or authorized access to a test installation. Back up user configuration first. Prefer a separate test game installation and test user-data directory. Never change a user's main save or mod configuration without explicit approval.

### 14.5 Verification reporting

When reporting verification, list exact commands and their actual results. Distinguish:

- passed;
- failed;
- skipped/not run;
- blocked by unavailable Windows/game environment.

Never report “all tests pass” if only a subset was run.

---

## 15. Documentation standards

Documentation must describe the implementation that exists, not an imagined future architecture.

- Update relevant docs when behavior, a public interface, a database schema, or a significant architectural decision changes.
- Keep ADRs short and decision-focused: context, decision, consequences, status, and references.
- Record version-sensitive RimWorld behavior and the source/version used to verify it.
- Mark uncertain statements as unverified.
- Avoid repeating the same requirement in multiple documents; link to the canonical section instead.
- Include examples only when they match the actual implementation.
- Keep README focused on what the project is, current status, setup, and user-facing usage.
- Keep `AGENTS.md` focused on agent behavior and durable project constraints; do not turn it into a copy of every implementation detail.

Suggested repository documents as they become necessary:

```text
docs/
├── product/
│   ├── PRD.md
│   ├── SRS.md
│   └── SCOPE.md
├── architecture/
│   ├── OVERVIEW.md
│   ├── DOMAIN_MODEL.md
│   ├── DATA_FLOW.md
│   └── ADR/
├── integrations/
│   └── rimworld/
│       ├── RESEARCH.md
│       ├── SPECIFICATION.md
│       ├── METADATA.md
│       ├── CONFIGURATION.md
│       └── COMPATIBILITY.md
├── testing/
│   ├── TEST_PLAN.md
│   └── ACCEPTANCE_CRITERIA.md
└── security/
    └── THREAT_MODEL.md
```

Create each file only when it has meaningful content or is required for the active phase.

---

## 16. Logging, diagnostics, and privacy

- Use structured logs with operation IDs and meaningful context.
- Prefer `tracing` once logging is introduced.
- Do not log passwords, tokens, credentials, or private authentication data.
- Do not dump full mod archives, full XML documents, or large user files into logs.
- Avoid exposing the user's Windows account name in user-facing error messages where a generic path description suffices.
- Keep diagnostic logs local by default.
- Do not add telemetry or automatic upload of diagnostics without an explicit product decision and user disclosure.
- Include enough information to diagnose failures: operation type, target game, relevant path, mod identity, and error source, subject to privacy considerations.

---

## 17. Build, lint, and verification commands

Do not invent commands before inspecting the current project manifest and installed toolchain. Use the commands supported by the actual project.

Once a Cargo package exists, the expected baseline checks are typically:

```powershell
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo build --release
```

If the repository later becomes a Cargo workspace, use workspace-aware commands where appropriate, for example:

```powershell
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --all-targets
```

Only use `--all-features` if the project actually defines and tests a meaningful feature matrix. Do not add fake features simply to make a generic command work.

For Windows release verification, confirm the actual target triple and toolchain installed before prescribing a cross-target build. Run at least one real build on Windows before claiming Windows support.

If a command fails:

1. Read the complete relevant error.
2. Determine whether it is caused by the change, environment, or an existing issue.
3. Fix only within the requested scope.
4. Re-run the relevant check.
5. Report any remaining failure accurately.

---

## 18. Git and change-management rules

- Keep changes focused and reviewable.
- Inspect `git diff` before finishing.
- Check for accidental changes to lockfiles, generated files, user configuration, or unrelated assets.
- Do not hand-edit `Cargo.lock`; use Cargo to update it.
- Do not manually edit generated Slint/build outputs unless the repository explicitly documents that workflow.
- Do not commit unless asked.
- If asked to commit, use a descriptive message and ensure the requested checks have run.
- Never force-push or rewrite shared history without explicit instruction.

---

## 19. Definition of done

A task is done only when all applicable conditions are satisfied:

- The change implements the requested behavior and no unrelated feature creep.
- Relevant requirements/specifications are updated if the behavior or decision changed.
- The implementation respects the domain/application/adapter/infrastructure/presentation boundaries.
- Errors are handled explicitly and user data is protected.
- Tests cover normal behavior and relevant failure paths.
- Formatting, linting, tests, and builds have been run as applicable.
- The diff has been reviewed for unrelated or destructive changes.
- Known limitations and unverified assumptions are documented.
- The final report states exactly what changed and what was verified.

For security-sensitive code, “works on the happy path” is not sufficient.

---

## 20. How to respond to implementation requests

For a non-trivial task, report:

1. **Scope:** phase and requirement IDs being addressed.
2. **Plan:** concise steps and the files/components likely to change.
3. **Implementation:** what was changed and why.
4. **Verification:** exact commands/tests run and their results.
5. **Limitations:** unverified game behavior, skipped tests, or remaining risks.
6. **Next gate:** what is required before proceeding to the next phase.

Do not ask the user to repeat information already present in this file or repository. Ask one focused question only when a material decision cannot be resolved safely from the documented requirements. Otherwise make the safest bounded implementation and record the unresolved issue.

Do not claim that a phase is complete simply because its code compiles. Phase exit criteria must be demonstrated.

---

## 21. Primary reference links

Use current documentation and verify version-sensitive claims before relying on them.

### OpenCode

- Instructions and `AGENTS.md` discovery: <https://opencode.ai/docs/instructions>

### Rust

- The Rust Book: <https://doc.rust-lang.org/book/>
- Cargo reference: <https://doc.rust-lang.org/cargo/reference/>
- Rust standard library: <https://doc.rust-lang.org/std/>

### Slint

- Slint documentation: <https://docs.slint.dev/latest/>
- Slint FAQ and licensing: <https://slint.dev/faqs>
- Windows packaging: <https://docs.slint.dev/latest/docs/slint/guide/platforms/desktop/packaging/windows/>

### RimWorld

- Ludeon — RimWorld 1.7 release: <https://ludeon.com/blog/2026/12/update-1-7-is-out-now/>
- RimWorld mod folder structure: <https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_Folder_Structure>
- RimWorld `About.xml`: <https://rimworldwiki.com/wiki/Modding_Tutorials/About.xml>
- RimWorld modding hub: <https://rimworldwiki.com/wiki/Modding_Tutorials>
- Steam Workshop App ID reference: <https://store.steampowered.com/app/294100/RimWorld/>

Community-maintained RimWorld references are useful, but confirm important behavior against the target game version and controlled installations. Do not treat a community wiki as an official, stable API contract.

---

## 22. Final governing rule

**Do not build what has not been justified. Do not omit what is required for correctness, safety, or recoverability. Do not claim what has not been verified.**

The goal is not to create the most abstract or elaborate mod manager. The goal is to create a reliable RimWorld-first product with a clean path toward supporting additional games when real requirements justify that work.
