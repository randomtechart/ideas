# Bink Production Suite

## Implementation Plan and Technical Specification

**Target:** Unity project using a modified RAD Bink Unity integration\
**Prepared:** December 2026\
**Purpose:** A development-only tool suite for inspecting, managing,
optimizing, validating, and externally profiling Bink video assets.

------------------------------------------------------------------------

## 1. Project context

The game uses a **modified version of RAD's Bink Unity integration**.
Bink videos are attached to GameObjects through an existing Bink
component. The team has access to the C# source for the Unity-facing
integration.

The suite must work with that existing implementation rather than
replacing it.

### Hard constraints

1.  **No game runtime code changes.** Do not add or modify runtime
    MonoBehaviours, player wrappers, playback managers, native plugin
    interfaces, telemetry hooks, or game logic.
2.  **Everything must be removable before release.** New Unity tooling
    must be isolated in Editor-only assemblies/packages. The standalone
    application must not be a runtime dependency.
3.  **Treat the existing Bink integration as read-only.** Inspect its
    source and serialized data to understand it. Do not patch it as part
    of this project.
4.  **Read-only by default.** Scanning and reporting must not modify
    project assets. Any batch edit must have an explicit preview and
    user confirmation.
5.  **Preserve originals.** Video processing writes to a staging/output
    location. Never overwrite source videos automatically.
6.  **Distinguish facts from estimates.** Report file metadata,
    theoretical memory estimates, and measured process metrics
    separately.
7.  **Do not assume RAD defaults match the modified integration.** The
    actual C# source and project structure are the specification.

### Primary objectives

-   Build a searchable inventory of all Bink files.
-   Map video files to existing GameObjects, scenes, prefabs, and
    serialized component settings.
-   Batch inspect and safely configure existing Bink components.
-   Identify missing, unused, duplicate, outdated, or inconsistent video
    assets.
-   Compare compression variants and manage batch processing.
-   Validate packaged video content in completed builds.
-   Measure whole-process performance externally during repeatable
    playback scenarios.
-   Generate reusable JSON/CSV/HTML reports that can be consumed by
    other tools or AI assistants.

------------------------------------------------------------------------

## 2. Architecture overview

Build three cooperating layers connected by versioned JSON manifests and
ordinary files.

``` text
Bink Production Suite/
|
+-- Standalone Bink Manager
|   +-- Video Library Analyzer
|   +-- Storage and Memory Analyzer
|   +-- Compression Workbench
|   +-- Preview and Contact Sheet tools
|   +-- Database and Reports
|
+-- Unity Bink Editor Toolkit
|   +-- Integration Inspector
|   +-- Component Inspector
|   +-- Mass Setup Manager
|   +-- Scene and Prefab Auditor
|   +-- Reference Map
|   +-- Manifest Exporter
|
+-- Build and Performance Lab
    +-- Build Content Auditor
    +-- Build Comparison
    +-- External Performance Monitor
    +-- Scenario Runner / Session Logger
    +-- Performance Reports
```

### Layer A: Standalone Bink Manager

Suggested technology: C# with WPF or WinUI, SQLite, JSON configuration.

Responsibilities: - Scan video folders independently of Unity. - Extract
available file metadata. - Maintain a searchable catalog. - Generate
thumbnails/contact sheets. - Orchestrate approved RAD command-line
tools. - Compare source and processed files. - Generate manifests and
reports.

### Layer B: Unity Bink Editor Toolkit

Suggested technology: C# Unity Editor extension in a separate
Editor-only assembly definition or package.

Responsibilities: - Inspect the actual modified Bink component and its
serialized fields. - Find Bink components in scenes and prefabs. - Map
component references to video files. - Validate existing
configuration. - Offer carefully controlled batch edits to fields that
already exist. - Export project-reference manifests.

### Layer C: Build and Performance Lab

Suggested technology: standalone C# application/utilities.

Responsibilities: - Scan completed build folders. - Compare packaged
video content with approved manifests. - Launch existing development
builds. - Collect OS-level process/system metrics. - Record test
scenarios and compare runs.

### Communication

Use files rather than runtime communication: - Versioned JSON
manifests. - CSV reports. - HTML reports. - SQLite catalog. - Optional
generated thumbnail cache.

No new runtime assembly, asset, component, native library, or build hook
should be required by the game.

------------------------------------------------------------------------

## 3. Module A --- Video Library Analyzer

**Execution:** Standalone application.\
**Priority:** Very high; foundation for the rest of the suite.

### Features

1.  Recursively scan user-selected folders for Bink files.
2.  Catalog:
    -   Filename and extension.
    -   Relative and absolute path (keep shared manifests
        project-relative where possible).
    -   File size in bytes.
    -   Last modified timestamp.
    -   Cryptographic hash, preferably SHA-256.
    -   Resolution.
    -   Frame rate.
    -   Duration.
    -   Frame count, if available.
    -   Audio track information, if available.
    -   Bink version/format information, if available.
    -   Data-rate information, if available from supported RAD tools.
3.  Generate thumbnail images and contact sheets.
4.  Provide search and filters for:
    -   Filename.
    -   Folder.
    -   File size.
    -   Resolution.
    -   Frame rate.
    -   Duration.
    -   Audio presence/track count.
    -   Hash.
    -   Unity usage status, when a Unity manifest is loaded.
5.  Compare two files or encodes:
    -   Size delta and percentage saved.
    -   Metadata differences.
    -   Hash equality.
    -   Thumbnail/frame comparison for human review.
6.  Export catalog data to CSV and JSON.
7.  Support incremental rescans using timestamps and hashes, while
    allowing a full verification scan.

### Important behavior

-   A metadata field that cannot be determined must be marked `unknown`
    or omitted, not guessed.
-   Hashing should be configurable because hashing a very large library
    can take time.
-   Do not treat same filename as proof of duplicate content.
-   Exact duplicates are identified by matching hashes.

### Acceptance criteria

-   Repeated scans of an unchanged library produce consistent results.
-   Exact duplicates are detected even if filenames and folders differ.
-   Unsupported/corrupt files are reported without stopping the entire
    scan.
-   The user can search and export the complete inventory.

------------------------------------------------------------------------

## 4. Module B --- Storage and Memory Analyzer

**Execution:** Standalone application, using inventory data and optional
Unity/build manifests.

### Keep three measurements separate

1.  **Compressed storage:** actual Bink file size on disk.
2.  **Decoded-memory estimate:** theoretical memory required for decoded
    frames/surfaces based on resolution, pixel format assumptions, and
    buffering assumptions.
3.  **Runtime process memory:** actual externally measured memory of the
    running game process.

These values are not interchangeable. Bink file size does not equal
runtime memory usage.

### Features

-   Total compressed video storage by folder, category, project, and
    build.
-   Largest-file rankings.
-   Exact duplicate storage report.
-   Storage contribution by scene/category, when reference manifests
    permit it.
-   Decoded-surface memory calculator.
-   User-defined scenario estimates for one, two, or more simultaneous
    videos.
-   Configurable assumptions for pixel format, number of surfaces, and
    buffering.
-   Data-rate graphs/peak analysis when supported by available RAD
    tooling.
-   Optimization candidate list.

### Report every estimate with

-   Formula used.
-   Input dimensions and frame format assumptions.
-   Number of buffers/surfaces assumed.
-   Any unknown variables.
-   Clear label: `ESTIMATE`, not measured runtime memory.

### Acceptance criteria

-   Compressed storage totals match filesystem totals.
-   Estimates expose all assumptions.
-   The UI never presents estimated decoded memory as actual Bink
    allocation or total process memory.

------------------------------------------------------------------------

## 5. Module C --- Batch Compression and Optimization Workbench

**Execution:** Standalone application orchestrating approved RAD tools.

### Features

-   Configure paths to approved RAD command-line utilities.
-   Detect tool availability and record tool versions.
-   Batch process selected files or folders.
-   Queue jobs and support unattended processing where the RAD tools
    permit.
-   Define named project presets, for example:
    -   Maximum Quality.
    -   High Quality.
    -   Balanced.
    -   Storage Optimized.
    -   Low Data Rate.
-   Allow project-specific parameters to be configured rather than
    assuming one preset fits all videos.
-   Run short-range/sample encodes before full processing when
    supported.
-   Record command line, settings, source hash, output hash, tool
    version, start/end time, exit code, and logs.
-   Compare source/output:
    -   File size and percentage change.
    -   Resolution, frame rate, duration, and audio metadata.
    -   Visual sample frames/contact sheets.
    -   Data-rate analysis when available.
-   Support pause/resume/retry where feasible.
-   Write all results to a staging directory.
-   Require explicit approval before promoting an output to the
    production asset location.

### Safety requirements

-   Never overwrite originals automatically.
-   Never promote partial or failed output.
-   Check available disk space before starting large jobs.
-   Use temporary output names and atomic finalization where possible.
-   Keep a processing history so an encode can be reproduced.
-   Test resulting videos in the existing game before approving them for
    production.

### Acceptance criteria

-   Batch jobs are reproducible from recorded settings.
-   Failures do not corrupt source assets.
-   The user can review results before replacement.
-   The workbench can process a representative folder and produce a
    useful comparison report.

------------------------------------------------------------------------

## 6. Module D --- Unity Bink Component Inspector

**Execution:** Unity Editor-only.\
**Priority:** First Unity feature to build.

This module is integration-specific. Its design must be based on the
actual C# source, not assumptions about the stock RAD integration.

### Source discovery

Inspect the current integration to identify: - Main Bink `MonoBehaviour`
attached to GameObjects. - Related component types. - Serialized fields
and their types. - How a Bink file is assigned or identified. - Whether
the reference is a Unity asset reference, path string, GUID, Resources
path, StreamingAssets path, or custom identifier. - Existing custom
Inspectors and PropertyDrawers. - Importers and asset postprocessors. -
Existing Editor utilities. - C# to native plugin boundary (for
understanding only; do not modify it). - Any platform-specific
configuration.

### Inspector features

-   Find existing Bink components in the current scene.
-   Display GameObject name and hierarchy path.
-   Display component type.
-   Display the assigned video/reference field.
-   Display all relevant serialized playback/configuration fields.
-   Show whether the referenced file exists.
-   Show asset path and file size where resolvable.
-   Show duplicate assignments within the scene.
-   Provide selection/ping actions to locate the GameObject or asset.
-   Provide read-only inspection mode as the default.

### Acceptance criteria

-   Correctly identifies the actual Bink component(s).
-   Shows the correct serialized values without changing them.
-   Handles missing references gracefully.
-   Does not dirty or save scenes merely by inspecting them.

------------------------------------------------------------------------

## 7. Module E --- Unity Bink Mass Setup Manager

**Execution:** Unity Editor-only.

### Features

-   Select multiple existing Bink components.
-   Display common and differing serialized settings.
-   Bulk-assign video references.
-   Bulk-edit only fields already supported by the existing component.
-   Validate naming conventions and folder rules.
-   Validate settings against project-defined profiles.
-   Preview all proposed changes before applying.
-   Record changed assets, components, properties, old values, and new
    values.
-   Use Unity Undo where supported.
-   Provide a revert/recovery strategy for operations that cannot be
    fully undone.

### Example validation profiles

Profiles are validation rules, not new runtime settings: - Intro. -
Background loop. - Bonus animation. - Transition. - Attract mode. -
Small UI animation.

Each profile may specify expected filename patterns, resolution ranges,
frame-rate ranges, audio expectations, file-size warnings, and folder
conventions.

### Safety requirements

-   Do not add new fields or runtime components.
-   Do not change fields that are not explicitly approved.
-   Never silently change assets during a scan.
-   Use dry-run mode by default.
-   Log all writes.

### Acceptance criteria

-   A user can preview a batch change and cancel without changes.
-   Applied changes are logged and recoverable.
-   Only supported existing serialized fields can be edited.

------------------------------------------------------------------------

## 8. Module F --- Unity Scene and Prefab Auditor / Reference Map

**Execution:** Unity Editor-only.

### Main purpose

Connect each Bink video file to every known GameObject, scene, prefab,
and component that references it.

### Video-to-GameObject reverse lookup

Selecting a video should show: - All scenes referencing it. - All
prefabs referencing it. - GameObject names. - Full hierarchy paths. -
Component types. - Relevant serialized settings. - Number of
references. - Whether the reference resolves to an existing file.

### Scene/prefab forward lookup

Selecting a scene or prefab should show: - All Bink components. - All
referenced videos. - Total compressed size of referenced videos. -
Missing references. - Duplicate assignments. - Configuration validation
results.

### Audit checks

-   Missing video file.
-   Missing Unity asset reference.
-   Unreferenced video candidates.
-   Exact duplicate files.
-   Inconsistent configuration for the same video.
-   Naming violations.
-   References to outdated/replaced assets.
-   Unexpected video files in project locations.

### Unity edge cases to test

-   Inactive GameObjects.
-   Nested prefabs.
-   Prefab variants.
-   Additively loaded scenes.
-   Unloaded scenes.
-   Missing scripts/components.
-   Moved/renamed assets.
-   Indirect or string-based references.

### Critical limitation

A static scan cannot always prove a video is unused if the game loads it
dynamically by a constructed path, external configuration, or
runtime-generated identifier. Distinguish: - `Referenced`: a static
reference was found. - `No static reference found`: scanner did not find
a known reference. - `Confirmed unused`: only use when the project's
loading conventions make that conclusion reliable.

### Acceptance criteria

-   Results match manually checked samples.
-   Inactive objects and prefab cases are handled.
-   Scanning does not automatically save or modify scenes.
-   Limitations around dynamic loading are documented.

------------------------------------------------------------------------

## 9. Module G --- Build Content Auditor

**Execution:** Standalone application.

### Features

-   Scan a completed build folder.
-   Inventory all packaged Bink videos.
-   Compare build inventory against the approved video-library manifest.
-   Compare packaged content against Unity reference manifest.
-   Detect:
    -   Missing expected videos.
    -   Unexpected videos.
    -   Exact duplicates.
    -   Hash mismatches.
    -   Outdated versions.
    -   Case/path discrepancies.
-   Calculate total packaged video storage.
-   Compare two builds and report added, removed, changed, and
    size-delta files.
-   Generate a release checklist and HTML/CSV report.

### Acceptance criteria

-   A known-good build passes.
-   Test builds with deliberately missing/changed files fail with clear
    diagnostics.
-   The auditor does not need to execute or modify the game.

------------------------------------------------------------------------

## 10. Module H --- External Performance Lab

**Execution:** Standalone external monitoring. No injection or game
changes.

### Goal

Measure whole-process/system behavior while a tester runs repeatable
video playback scenarios in the existing game.

### Potential measurements

Depending on OS, hardware, permissions, and available counters: -
Process working set. - Private bytes/commit. - CPU utilization. - System
RAM usage. - GPU utilization. - GPU memory usage. - Disk read activity
and throughput. - Startup time. - Frame rate only where it can be
observed reliably through external means.

### Scenario workflow

1.  Select an existing development build.
2.  Record build identifier, machine, OS, GPU/driver, resolution, and
    test configuration.
3.  Launch the game normally.
4.  Capture a baseline/idle period.
5.  Tester performs a scenario and marks it in the tool, such as:
    -   Main menu idle.
    -   Intro playback.
    -   Bonus transition.
    -   Bonus background loop.
    -   Repeated transitions.
    -   Extended play session.
6.  Continue recording.
7.  Stop and save the session.
8.  Generate graphs and compare against previous sessions/builds.

### Important limitations

-   Without existing game telemetry, the tool cannot reliably attribute
    a particular allocation or decoder instance to an individual video.
-   Process memory includes all game activity, not only Bink.
-   External GPU and frame-rate metrics vary by platform and driver.
-   Report scenario correlations, not unsupported per-video causation.

### Acceptance criteria

-   Repeated test runs can be compared.
-   Reports include test conditions and measurement availability.
-   Estimated and measured values are clearly separated.
-   No game code or executable modification is required.

------------------------------------------------------------------------

## 11. Supporting utilities

Build these as small features that can be shared by the main modules.

  -----------------------------------------------------------------------
  Utility                             Purpose
  ----------------------------------- -----------------------------------
  Contact Sheet Generator             Create tiled preview frames for
                                      quick review.

  Duplicate Finder                    Identify exact duplicates by hash.

  Similarity Finder                   Flag visually similar clips using
                                      generated frame samples; human
                                      review required.

  Duration Validator                  Flag clips outside project-defined
                                      duration ranges.

  Frame Rate Validator                Flag unexpected frame rates.

  Resolution Comparator               Find outlier resolutions and
                                      similarly named variants.

  Audio Track Inspector               Report audio presence and track
                                      metadata where available.

  Bink Integrity Checker              Detect unreadable or incomplete
                                      files.

  Data Rate Heatmap                   Visualize data rate over time where
                                      supported.

  Folder Watcher                      Monitor incoming delivery folders
                                      and rescan changed files.

  Storage Budget Tracker              Compare storage totals against
                                      configured budgets.

  Build Diff Tool                     Compare packaged video inventories
                                      across builds.

  Delivery Report Generator           Create a release-ready report.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Development roadmap

### Phase 0 --- Integration discovery and proof of concept

**Deliverables** - Review the existing Bink C# source. - Identify the
actual Bink component and related classes. - Document serialized fields
and reference model. - Inspect existing custom Editor
scripts/importers. - Test how scenes and prefabs store the component. -
Confirm a separate Editor-only assembly can access the needed data
without runtime dependencies.

**Exit criteria** - Integration Discovery Note completed. - One test
scene and one prefab can be scanned. - No runtime assembly or game
behavior changes.

### Phase 1 --- Video inventory MVP

**Deliverables** - Standalone scanner. - File hashes and storage
totals. - Available metadata extraction. - Search/filter. - Exact
duplicate detection. - CSV/JSON export. - Basic SQLite catalog.

**Exit criteria** - Representative library scans reliably. - Results are
repeatable. - Unsupported/corrupt files are reported.

### Phase 2 --- Unity Component Inspector and Reference Map MVP

**Deliverables** - Discover existing Bink components. - Inspect
serialized fields. - Scan scenes and prefabs. - Map references to
files. - Missing-reference report. - Unreferenced-candidate report. -
Export versioned Unity manifest.

**Exit criteria** - Manually verified samples match scanner output. - No
scene is modified just by scanning.

### Phase 3 --- Mass Setup and validation

**Deliverables** - Multi-component selection. - Bulk assignment and
editing of approved existing fields. - Validation profiles. - Dry-run
preview. - Undo/recovery and operation logs.

**Exit criteria** - Changes are explicit, logged, and recoverable. - No
new runtime behavior is introduced.

### Phase 4 --- Compression Workbench

**Deliverables** - RAD tool discovery/configuration. - Presets. - Batch
queue and logs. - Staging output. - Source/output comparison. -
Approval-based promotion.

**Exit criteria** - Jobs are reproducible. - Originals remain intact. -
Failed jobs do not corrupt production assets.

### Phase 5 --- Build Content Auditor

**Deliverables** - Build folder scanner. - Manifest comparison. - Hash
verification. - Build-to-build diff. - Release report.

**Exit criteria** - Known-good and deliberately broken test builds
produce expected results.

### Phase 6 --- External Performance Lab

**Deliverables** - Process/system monitoring. - Session/scenario
markers. - Time-series capture. - Build/run comparisons. - Reports and
charts.

**Exit criteria** - Repeatable measurements with documented limitations.

### Phase 7 --- Hardening and rollout

**Deliverables** - Large-project performance testing. - Error handling
and logging. - Documentation. - Tool packaging. - Removal checklist. -
Clean build verification.

**Exit criteria** - Tooling can be removed cleanly. - The game still
builds and runs as before.

------------------------------------------------------------------------

## 13. Recommended MVP

Do not build every module at once. The first usable release should be:

1.  Standalone Video Library Analyzer:
    -   Scan folders.
    -   Hash files.
    -   Record size and available metadata.
    -   Search/filter.
    -   Export JSON/CSV.
2.  Unity Bink Component Inspector:
    -   Find components.
    -   Display their existing serialized values.
    -   Resolve their video references.
3.  Scene/Prefab Reference Map:
    -   Map videos to GameObjects/scenes/prefabs.
    -   Find missing references.
    -   Identify files with no static references.
4.  Basic reports:
    -   Largest videos.
    -   Exact duplicates.
    -   Missing references.
    -   Unreferenced candidates.
    -   Total storage.

Defer mass editing, compression automation, and performance monitoring
until the inventory/reference model is trustworthy.

------------------------------------------------------------------------

## 14. Technical implementation guidance

### Standalone application

Suggested structure:

``` text
BinkProductionSuite/
├── BinkManager.sln
├── src/
│   ├── BinkManager.App/
│   ├── BinkManager.Core/
│   ├── BinkManager.VideoCatalog/
│   ├── BinkManager.Metadata/
│   ├── BinkManager.Hashing/
│   ├── BinkManager.Compression/
│   ├── BinkManager.Reporting/
│   ├── BinkManager.BuildAudit/
│   └── BinkManager.Performance/
├── tests/
├── schemas/
├── docs/
└── samples/
```

Recommended responsibilities: - `App`: UI, navigation, settings. -
`Core`: shared models, logging, job orchestration. - `VideoCatalog`:
folder scanning and catalog database. - `Metadata`: metadata adapters
and RAD tool output parsing. - `Hashing`: file identity and duplicate
detection. - `Compression`: process orchestration for approved RAD
utilities. - `Reporting`: CSV/JSON/HTML report generation. -
`BuildAudit`: build folder comparison. - `Performance`: external
process/system metrics.

Use interfaces/adapters around RAD tools so tool versions and output
formats can be handled independently.

### Unity Editor extension

Suggested structure:

``` text
UnityBinkEditorToolkit/
├── package.json
├── Runtime/                  # Must remain empty; do not create runtime code.
├── Editor/
│   ├── UnityBinkEditorToolkit.Editor.asmdef
│   ├── Integration/
│   ├── Inspection/
│   ├── SceneScanning/
│   ├── PrefabScanning/
│   ├── ReferenceMapping/
│   ├── Validation/
│   ├── BatchOperations/
│   ├── ManifestExport/
│   └── UI/
└── Documentation~/
```

The package should contain no runtime assembly. If Unity package
conventions or a specific Unity version require a different layout,
preserve the same rule: all code must compile only in the Editor.

### Data and storage

-   SQLite for the standalone catalog.
-   JSON for interchange and configuration.
-   CSV for quick spreadsheet review.
-   HTML for human-readable reports.
-   Store app database/cache outside the Unity project by default.
-   Keep generated Unity-side data in a dedicated tool-owned folder and
    make it safe to delete.

------------------------------------------------------------------------

## 15. Versioned manifest design

The manifest is the contract between the standalone app, Unity Editor
extension, and build auditor.

Example shape (illustrative; refine after source discovery):

``` json
{
  "schemaVersion": 1,
  "projectId": "ProjectIdentifier",
  "generatedAtUtc": "2026-12-15T00:00:00Z",
  "unityVersion": "UnityVersion",
  "integrationVersion": "CustomIntegrationVersion",
  "videoFiles": [
    {
      "relativePath": "Assets/Movies/Bonus/Bonus_Background_01.bik",
      "fileName": "Bonus_Background_01.bik",
      "sizeBytes": 123456789,
      "sha256": "hash-value",
      "metadata": {
        "width": 1920,
        "height": 1080,
        "frameRate": 30,
        "durationSeconds": 45.0,
        "audioTrackCount": 0
      },
      "metadataSource": "tool-or-parser-name"
    }
  ],
  "references": [
    {
      "assetPath": "Assets/Scenes/Bonus.unity",
      "containerType": "Scene",
      "gameObjectPath": "BonusScreen/BackgroundVideo",
      "componentType": "Namespace.ExistingBinkComponent",
      "referenceProperty": "ActualSerializedPropertyName",
      "videoRelativePath": "Assets/Movies/Bonus/Bonus_Background_01.bik",
      "settings": {}
    }
  ]
}
```

Rules: - The example property and component names are placeholders, not
assumptions about the actual integration. - Do not serialize sensitive
machine paths into shared manifests. - Add schema migration/versioning
from the beginning. - Preserve unknown metadata as unknown rather than
inventing defaults. - Include scan warnings and incomplete-scan
indicators. - Consider stable Unity asset GUIDs when appropriate, while
retaining human-readable paths.

------------------------------------------------------------------------

## 16. Testing strategy

### Video scanning

-   Nested folders.
-   Unicode and unusual filenames.
-   Very large files.
-   Corrupt/truncated files.
-   Duplicate content with different names.
-   Permission-denied folders.
-   File changes during scan.

### Unity scanning

-   Active and inactive GameObjects.
-   Nested prefabs and variants.
-   Unloaded scenes.
-   Additive scenes.
-   Missing scripts.
-   Missing video files.
-   Renamed/moved assets.
-   Indirect/dynamic references.
-   Scenes that are already dirty before scanning.

### Batch editing

-   Dry-run.
-   Cancel.
-   Undo.
-   Partial failure.
-   Read-only assets.
-   Source-control checkout requirements.
-   Reopen project and verify persisted values.

### Compression

-   Missing RAD executable.
-   Unsupported input.
-   Failed encode.
-   Interrupted job.
-   Disk full.
-   Output file already exists.
-   Source preservation.
-   Visual quality review.
-   Playback verification in the existing game.

### Build audit

-   Missing video.
-   Unexpected video.
-   Hash mismatch.
-   Duplicate packaged content.
-   Path/case mismatch.
-   Different build versions.

### Performance lab

-   Idle baseline.
-   Repeat runs.
-   Long sessions.
-   Monitoring permission failure.
-   Missing GPU counters.
-   Different hardware and driver versions.

------------------------------------------------------------------------

## 17. Risks and limitations

  -----------------------------------------------------------------------
  Risk / limitation                   Mitigation
  ----------------------------------- -----------------------------------
  Modified integration differs from   Inspect the actual source and test
  stock RAD documentation             against a representative project.

  Video references may be indirect or Separate known static references
  dynamically constructed             from unverified/dynamic loading. Do
                                      not falsely label files unused.

  Scene scanning may dirty assets     Use read-only inspection; preserve
                                      pre-existing dirty state; never
                                      auto-save.

  Compression can alter quality or    Preserve originals, compare
  playback behavior                   representative frames, and verify
                                      in the existing game.

  External monitoring cannot          Report whole-process metrics and
  attribute allocations to a specific scenario correlation only.
  video                               

  GPU counters differ across machines Record hardware/driver and mark
                                      unavailable metrics clearly.

  Tool removal may leave generated    Keep tool-owned data isolated and
  data                                provide a removal checklist.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 18. Definition of done

The suite is complete when:

-   No game runtime code or native Bink integration has been changed.
-   Unity tooling is isolated in Editor-only assemblies and can be
    removed.
-   The standalone app can catalog the production video library.
-   The Unity auditor can identify existing Bink components and map
    references within documented limits.
-   Batch edits are explicit, previewed, logged, and recoverable.
-   Compression jobs preserve originals and record reproducible
    settings.
-   Build audits detect missing, unexpected, duplicate, and changed
    video assets.
-   Performance reports clearly distinguish measured process data from
    estimates.
-   A removal test confirms the project still builds and runs after all
    suite tooling is removed.

------------------------------------------------------------------------

## 19. Immediate next steps

1.  Collect the main Bink MonoBehaviour source file.
2.  Collect related custom Inspector, PropertyDrawer, importer, and
    Editor scripts.
3.  Create a safe test branch or small test project containing:
    -   One representative scene.
    -   One representative prefab.
    -   Several Bink GameObjects.
    -   A few Bink files, including a missing-reference test.
4.  Write an Integration Discovery Note documenting:
    -   Component types.
    -   Serialized fields.
    -   Video-reference representation.
    -   Existing Editor integration.
    -   Scene/prefab scan approach.
    -   Build-copy conventions.
5.  Build a read-only Editor window that lists Bink components and their
    video references.
6.  Build the standalone scanner and export the first versioned JSON
    manifest.
7.  Compare both inventories manually and resolve mismatches before
    expanding scope.

------------------------------------------------------------------------

## 20. Decisions to confirm during discovery

-   Which Unity versions must be supported?
-   Which target platforms must be supported (Windows, Linux, mobile,
    etc.)?
-   Which Bink file extensions/variants are used?
-   Does the component reference a Unity asset, a path string, or a
    custom identifier?
-   Where are videos stored in the project?
-   How are videos copied into the final build?
-   Which existing serialized fields are safe to batch-edit?
-   Which RAD command-line tools and licenses are available?
-   Which operating systems and performance counters are available on
    test machines?

------------------------------------------------------------------------

## 21. Instructions for a future AI implementation assistant

Use this document as the project specification. Work incrementally and
do not assume access to the Unity project or integration source until
the user supplies it.

**Before writing integration-specific code:** 1. Ask for or inspect the
main Bink component C# source and related Editor scripts. 2. Identify
actual serialized property names and reference semantics. 3. Confirm
Unity version and target platforms. 4. Propose the first small proof of
concept before expanding the codebase.

**Implementation rules:** - Never modify the game's runtime code or
native Bink plugin. - Never add runtime components or player wrappers. -
Keep all Unity code Editor-only. - Default to read-only scans. - Preview
and log every batch write. - Preserve source videos. - Do not infer
unsupported metadata or reference relationships. - Clearly label
estimates and external measurements. - Include tests and a removal/build
verification step for each milestone.

**First coding task:** Build a read-only Unity Editor window that
discovers the existing Bink component(s), lists their serialized fields,
resolves the assigned video reference where possible, and exports a
simple JSON report. Do not implement batch editing or compression until
this proof of concept is verified against the real project.
