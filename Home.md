Welcome to the KotlForge wiki!

# KotlForge Wiki

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Module Reference](#module-reference)
4. [CLI Commands](#cli-commands)
5. [Configuration](#configuration)
6. [Watch Mode](#watch-mode)
7. [Deploy & ADB](#deploy--adb)
8. [Data Contracts](#data-contracts)
9. [CI/CD Pipelines](#cicd-pipelines)
10. [Local Development Setup](#local-development-setup)
11. [Contributing](#contributing)
12. [Epics & Backlog](#epics--backlog)
13. [Known Limitations](#known-limitations)

---

## Project Overview

KotlForge is a Kotlin-native command-line tool that orchestrates Android builds, deploys APKs to physical or emulated devices over ADB, and watches source trees for incremental rebuilds — all without modifying the target project.

**Key properties:**
- Non-invasive — never writes files into the Android project it builds
- Works with any project that has a Gradle Wrapper (`./gradlew`)
- Forwards `JAVA_HOME` and `ANDROID_HOME` to Gradle automatically
- Reports build output as structured JSON for CI integration
- Enforced code quality via Detekt static analysis

**Tech stack:**

| Layer | Choice |
|---|---|
| Language | Kotlin 2.1 (JVM) |
| Build system | Gradle 8.11 + Kotlin DSL |
| CLI framework | Clikt 4.x |
| Serialization | kotlinx.serialization |
| Logging | kotlin-logging + SLF4J + Logback |
| Testing | JUnit 5 + MockK |
| Static analysis | Detekt |
| CI/CD | GitHub Actions |

---

## Architecture

```
  User / Terminal
       |
       v
+----------------------+
|       cli            |  DoctorCommand  BuildCommand  DeployCommand  WatchCommand
+--+-------+------+----+
   |       |      |
   v       v      v
+----------+ +-------------+ +--------+
|diagnostics| | build-engine| | deploy |
|Toolchain  | | GradleRunner| | AdbLoc.|
|Detector   | | ProcessRun. | | Deploy.|
+-----------+ +------+------+ +---+----+
                     |             |
                     v             |
            +--------+------+      |
            |     core      |      |
            | BuildRequest  |      |
            | BuildResult   |<-----+
            | KotlForgeConf.|
            +---------------+
                     |
                     v
           +------------------+
           |  watch           |
           |  WatchEngine     |
           |  FileWatcher     |
           +------------------+
                     |
                     v
  +------------------------------------+
  | Target Android Project (external) |
  | ./gradlew assembleDebug            |
  | app/build/outputs/apk/debug/*.apk  |
  +------------------------------------+
```

**Module import rules (enforced):**
```
cli          → may import core, diagnostics, build-engine, deploy, watch
build-engine → may import core only
diagnostics  → may import core only
deploy       → may import core, build-engine
watch        → may import core, build-engine, deploy
core         → no internal imports
```
No circular dependencies. No module may import from `cli`.

---

## Module Reference

| Module | Package | Responsibility |
|---|---|---|
| `core` | `dev.kotlforge.core` | Shared data models: `BuildRequest`, `BuildResult`, `KotlForgeConfig`, `Diagnostic`, `ToolchainInfo` |
| `diagnostics` | `dev.kotlforge.diagnostics` | JDK and Android SDK detection, toolchain validation, `doctor` output |
| `build-engine` | `dev.kotlforge.engine` | Runs `./gradlew`, captures output, locates APK/AAB, writes failure logs |
| `deploy` | `dev.kotlforge.deploy` | ADB device discovery, WiFi pairing/connect, APK installation |
| `watch` | `dev.kotlforge.watch` | Java `WatchService` file monitoring, debounce, incremental rebuild loop |
| `cli` | `dev.kotlforge.cli` | Clikt-based entry point for all subcommands |

---

## CLI Commands

### `doctor`

Checks that the local machine has the required tools configured.

```
$ cli doctor

KotlForge Doctor
  JDK:         /path/to/jdk  [OK]
  Android SDK: /path/to/sdk  [OK]
```

### `build`

Builds an Android project using its own Gradle Wrapper. Never modifies the project.

```
$ cli build --project /path/to/android-app --variant debug

Building debug variant at: /path/to/android-app
Build successful (12345ms)
APK: /path/to/android-app/app/build/outputs/apk/debug/app-debug.apk (15360KB)
```

| Flag | Default | Description |
|---|---|---|
| `--project`, `-p` | `.` | Path to the Android project |
| `--variant`, `-v` | `debug` | Build variant (`debug` or `release`) |
| `--format` | `text` | Output format (`text` or `json`) |

### `deploy`

Builds and installs the APK to a connected Android device via ADB.

```
$ cli deploy --project /path/to/android-app
```

**WiFi pairing (Android 11+):**
```bash
# Pair once
cli deploy --pair 192.168.1.5:37853 --code 123456

# Connect
cli deploy --connect 192.168.1.5:5555

# Deploy
cli deploy --project /path/to/android-app
```

| Flag | Description |
|---|---|
| `--project`, `-p` | Path to the Android project |
| `--variant`, `-v` | Build variant (default: `debug`) |
| `--device`, `-d` | Target device serial (auto-selected if only one is connected) |
| `--pair` | WiFi pairing address (`ip:port`) |
| `--code` | Pairing code for WiFi pairing |
| `--connect` | WiFi connection address (`ip:port`) |

### `watch`

Watches source files and rebuilds (and optionally redeploys) automatically on every change.

```
$ cli watch --project /path/to/android-app --auto-deploy

[watch] Watching 1 path(s). Press Ctrl+C to stop.
[watch] Cycle 1 — 1 file(s) changed: Color.kt
[watch] Building debug...
[watch] Build succeeded in 12345ms
[watch]   APK: .../app-debug.apk
[watch] Deploying ...
[watch] Deployed to 192.168.1.5:5555
```

| Flag | Description |
|---|---|
| `--project`, `-p` | Path to the Android project |
| `--variant`, `-v` | Build variant (default: `debug`) |
| `--deploy`, `-d` | Deploy to this device serial after each successful build |
| `--auto-deploy` | Deploy to auto-selected device after each successful build |

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Build failure (Gradle exited non-zero) |
| `2` | Invalid arguments |
| `3` | Environment failure (doctor check failed) |

---

## Configuration

Add an optional `kotlforge.json` to your Android project root to customise behaviour:

```json
{
  "defaultVariant": "debug",
  "defaultTasks": [],
  "jdkPath": null,
  "watchPaths": ["src"],
  "watchIgnorePatterns": [
    "**/*.class",
    "**/build/**",
    "**/.gradle/**",
    "**/.git/**",
    "**/kotlforge-build.log"
  ]
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `defaultVariant` | `String` | `"debug"` | Build variant used when `--variant` is not passed |
| `defaultTasks` | `List<String>` | `[]` | Override Gradle tasks instead of `assemble<Variant>` |
| `jdkPath` | `String?` | `null` | Override `JAVA_HOME` for this project |
| `watchPaths` | `List<String>` | `["src"]` | Directories to monitor, relative to project root |
| `watchIgnorePatterns` | `List<String>` | see above | Glob patterns to skip — always include `**/build/**` |

> `kotlforge-build.log` is **always** in the default ignore list. This prevents the watcher from triggering a new build when it writes a failure log, which would create an infinite rebuild loop.

---

## Watch Mode

### How it works

```
  File saved on disk
        |
        v
  WatchService event
        |
        v  (300 ms debounce — coalesces rapid saves)
  WatchEngine
        |
        v
  GradleRunner.build()   <-- incremental, Gradle daemon stays warm
        |
       / \
      /   \
   OK     FAIL
    |       |
    |       +-- write kotlforge-build.log
    |           print ERROR diagnostics
    v
  ApkInstaller (if --auto-deploy)
        |
        v
  adb install -r -d -g <apk>
```

### Debounce

Rapid file saves (auto-format on save, IDE flushes) are coalesced into a single trigger with a 300 ms window. Only one Gradle build runs per burst.

### Failure logs

On build failure, `kotlforge-build.log` is written to the project root with the full Gradle stdout and stderr. It is **not** written on success. The path is printed in the error output for easy navigation.

### Shutdown

Ctrl+C triggers a JVM shutdown hook that:
1. Stops the `WatchService` file watcher
2. Flushes the debounce queue
3. Runs `./gradlew --stop` to terminate the Gradle daemon

### Known limitations

- macOS `WatchService` polls with ~2 s delay (kernel FSEvents limitation) — not instant
- NFS mounts, Docker bind mounts, and WSL2 paths may not deliver events reliably
- Large source trees (tens of thousands of files) may take a few seconds to register on first start
- One project per `kotlforge watch` process — run multiple processes for multi-project workspaces
- Watch triggers a full Gradle incremental build and APK reinstall — the app restarts on every deploy cycle (see [Hot Reload discussion](discussions) for future approaches)

---

## Deploy & ADB

KotlForge uses `adb install -r -d -g` for APK installation:

| Flag | Meaning |
|---|---|
| `-r` | Reinstall, keeping existing data |
| `-d` | Allow version downgrade |
| `-g` | Grant all runtime permissions automatically |

The `-d` and `-g` flags eliminate install prompts on the device during development cycles.

**Device auto-selection:** If only one device is connected, it is selected automatically. If multiple are connected, pass `--device <serial>` explicitly.

**ADB discovery order:**
1. `$ANDROID_HOME/platform-tools/adb`
2. `$ANDROID_SDK_ROOT/platform-tools/adb`
3. `adb` on `$PATH`

---

## Data Contracts

All cross-module types live in `:core`. No module defines its own version of these.

### BuildRequest

```kotlin
data class BuildRequest(
    val projectDir: Path,
    val variant: String = "debug",
    val tasks: List<String> = emptyList()
)
```

### BuildResult

```kotlin
data class BuildResult(
    val success: Boolean,
    val exitCode: Int,
    val durationMillis: Long,
    val artifacts: List<BuildArtifact> = emptyList(),
    val diagnostics: List<Diagnostic> = emptyList()
)
```

`success` is `true` only when exit code is 0 **and** at least one non-empty artifact was found.

### BuildArtifact

```kotlin
data class BuildArtifact(
    val type: ArtifactType,   // APK | AAB
    val path: String,
    val sizeBytes: Long
)
```

### Diagnostic

```kotlin
data class Diagnostic(
    val level: DiagnosticLevel,   // OK | WARNING | ERROR
    val message: String,
    val suggestion: String? = null
)
```

`ERROR` diagnostics must always include a `suggestion`. No secret values may appear in any field.

### ProcessRunner

```kotlin
interface ProcessRunner {
    fun run(
        command: List<String>,
        workingDir: File,
        timeoutSeconds: Long = 300
    ): ProcessResult
}
```

On timeout or cancellation: process is killed, `exitCode = -1`, timeout message written to `stderr`.

### JSON Report Schema (v1)

Written to `kotlforge-report.json` after every build when `--format json` is used:

```json
{
  "schemaVersion": "1",
  "status": "SUCCESS",
  "variant": "debug",
  "durationMillis": 18400,
  "artifacts": [
    { "type": "APK", "path": "app/build/outputs/apk/debug/app-debug.apk", "sizeBytes": 2457600 }
  ],
  "diagnostics": [
    { "level": "WARNING", "message": "...", "suggestion": "..." }
  ]
}
```

Adding new optional fields is backward-compatible. Removing or renaming fields requires incrementing `schemaVersion`.

---

## CI/CD Pipelines

| Pipeline | File | Trigger | Jobs |
|---|---|---|---|
| CI | `.github/workflows/ci.yml` | Every PR and push to `main` | Unit Tests, Static Analysis (Detekt), Build — run in parallel |
| Integration | `.github/workflows/integration.yml` | PRs touching build-related modules | Matrix APK build across AGP 8.1.4, 8.3.2, 8.6.1 |
| Release | `.github/workflows/release.yml` | Tags matching `v*` | Versioned distribution |

### CI jobs

**Unit Tests** — `./gradlew test`
- Uploads test reports as artifact on failure

**Static Analysis** — `./gradlew detekt`
- Uses `detekt.yml` at repo root
- Always uploads detekt HTML report as artifact

**Build** — `./gradlew build -x test`
- Verifies all modules compile cleanly

### Branch protection

The following status checks are required before merging to `main`:
- `Unit Tests`
- `Build`
- `Static Analysis`

### Integration matrix

The integration pipeline tests KotlForge against three AGP (Android Gradle Plugin) versions to catch compatibility regressions:

| AGP version | Android API | Build tools |
|---|---|---|
| 8.1.4 | 34 | 34.0.0 |
| 8.3.2 | 34 | 34.0.0 |
| 8.6.1 | 35 | 35.0.0 |

Each matrix run:
1. Clones the Google Sunflower sample app
2. Patches the AGP version in its `libs.versions.toml`
3. Runs `kotlforge build --project sunflower`
4. Verifies the APK is non-empty
5. Verifies `kotlforge-build.log` does **not** exist (success path must not write it)
6. Runs `kotlforge doctor` as a smoke test

---

## Local Development Setup

### Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | 17 or 21 | JDK 25 breaks Gradle 8.x — do not use |
| Android SDK | any recent | commandline tools sufficient, no Android Studio needed |
| ADB | bundled with SDK | required for `deploy` and `watch --auto-deploy` |

### Install JDK 17

```bash
brew install --cask sapmachine-jdk17
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
```

### Install Android SDK (without Android Studio)

```bash
brew install android-commandlinetools
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"
```

Persist both in your shell profile:

```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 17)' >> ~/.zshrc
echo 'export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools' >> ~/.zshrc
source ~/.zshrc
```

### Build KotlForge

```bash
git clone https://github.com/2025sl93046/KotlForge.git
cd KotlForge
./gradlew build
```

### Install the CLI locally

```bash
./gradlew :cli:installDist
```

The CLI binary lands at `./cli/build/install/cli/bin/cli`.

### Run against Sunflower (end-to-end test)

```bash
git clone https://github.com/android/sunflower /tmp/sunflower

JAVA_HOME=$(/usr/libexec/java_home -v 17) \
ANDROID_HOME=/opt/homebrew/share/android-commandlinetools \
./cli/build/install/cli/bin/cli build --project /tmp/sunflower
```

Expected:
```
Building debug variant at: /tmp/sunflower
Build successful
APK: /tmp/sunflower/app/build/outputs/apk/debug/app-debug.apk
```

### Useful Gradle tasks

```bash
./gradlew clean check        # compile, run all tests, run detekt
./gradlew test               # unit tests only
./gradlew detekt             # static analysis only
./gradlew build -x test      # build without tests
./gradlew :cli:installDist   # install CLI locally
```

---

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for the full guide. Summary:

- Branch from `main`: `feature/<name>` or `fix/<name>`, one issue per branch
- Link PRs to issues: `Closes #<number>`
- CI (Unit Tests + Build + Static Analysis) must pass before merge
- One approval required
- Commit messages in imperative present tense: `Add Gradle process runner`, `Fix APK path detection`
- Kotlin only — Detekt enforced via `./gradlew check`

### Proposing a contract change

Contracts are the shared types in `core/`. Changing them requires:

1. Open a GitHub Discussion tagged `contracts`
2. State which contract (7.1–7.5), what changes, and why
3. All team members comment ✅ before a PR is opened
4. PR updates both `docs/CONTRACTS.md` and the Kotlin source in `core/`
5. Merge only after all approve

---

## Epics & Backlog

Full backlog is in [docs/EPICS.md](../docs/EPICS.md). Summary:

| Epic | Module | Milestone | Story Points |
|---|---|---|---|
| 7 — Team Contracts | shared | Pre-MVP | 10 |
| 1 — Core API & Models | `core` | MVP 0.1 | 27 |
| 2 — Toolchain Detection | `diagnostics` | MVP 0.1 | 30 |
| 3 — Build Engine | `build-engine` | MVP 0.1 | 34 |
| 4 — CLI & Reporting | `cli` | MVP 0.1 | 33 |
| 5 — Sample App & CI | `samples` + `.github` | MVP 0.1 | 11 |
| 6 — Docs & OSS Hygiene | shared | MVP 0.1 | 10 |
| 8 — Wireless Deploy | `deploy` | MVP 0.2 | 27 |
| 9 — Hot Reload & Watch | `watch` | MVP 0.2 | 24 |

**Total: 206 story points**

### Sprint plan

| Week | Focus |
|---|---|
| 1 | Contracts agreed, modules compile, repo wired up |
| 2 | Skeleton CLI, `doctor` working, `ProcessRunner` tested |
| 3 | First end-to-end Gradle build + typed `BuildResult` |
| 4 | MVP hardening — APK validation, JSON report, CI green |
| 5 | Project generator, more diagnostics, full test coverage |
| 6 | Release candidate, demo, retrospective, tag `v0.1.0` |

### Epic dependency map

```
Epic 7 (contracts)
    |
    +---> Epic 1 (core models)
    |          |
    |          +---> Epic 3 (build engine) ---> Epic 5 (sample + CI)
    |          |          |                              ^
    |          |          +---> Epic 8 (deploy) ---------+
    |          |                      |
    |          |                      +---> Epic 9 (watch / hot reload)
    |          |
    |          +---> Epic 4 (CLI + reporting) -----------+
    |
    +---> Epic 2 (diagnostics) ---> Epic 4 (doctor command)
```

> Start Epic 7. Everything else is blocked until contracts are merged.

---

## Known Limitations

| Area | Limitation |
|---|---|
| Hot reload | Watch mode does a full APK reinstall and app restart on every change — no bytecode hot-swap. See [Hot Reload Discussion](discussions) for planned approaches. |
| macOS WatchService | Polls at ~2 s intervals rather than instant kernel notifications |
| NFS / Docker paths | File events may not be delivered reliably on virtual or networked filesystems |
| JDK version | JDK 25 is incompatible with Gradle 8.x — use JDK 17 or 21 |
| `adb install --incremental` | Not yet implemented — blocked on Android 11+ requirement verification |
| Windows Ctrl+C | SIGINT may not propagate to Gradle daemon on Windows — run `.\gradlew --stop` manually if needed |
| Multi-project workspace | One `kotlforge watch` process per project root |
