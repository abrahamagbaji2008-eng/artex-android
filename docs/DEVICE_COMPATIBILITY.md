# Device compatibility audit — Huawei Y6 Prime 2018

## Target device

- Android 8.0 Oreo (API 26)
- Qualcomm Snapdragon 425
- 3 GB RAM
- 32 GB internal storage
- ARM64 userspace is expected but must be verified on-device before selecting the final APK ABI.

## Preservation rules

This fork must preserve the upstream ARTEX backend, PostgreSQL data model, tool behavior, package name, app identity, and user workflows. Changes in this branch are limited to English localization, Android compatibility, reliability, diagnostics, and build/test infrastructure. Do not replace PostgreSQL, remove tools, or change backend semantics as a workaround.

## Repository baseline findings

- Upstream: https://github.com/Srysfu/artex-android
- Baseline commit: `07de11bd3d90e3b0bc051253a49eadf5a4facfe4`
- Package ID: `com.artex.mobile` (must remain unchanged; embedded Python paths depend on it).
- Minimum SDK: 24; target SDK: 27. Android 8.0 is API 26 and is within the declared range.
- The upstream notes that target SDK must remain below 29 because the app executes private-directory binaries.
- PostgreSQL assets currently include `assets/pg/lib/libpq.so`. The earlier runtime error therefore cannot be attributed to a missing repository file alone. The APK asset entry, extraction destination, file size, ELF architecture, DT_NEEDED dependencies, and actual linker search path must all be checked.
- The current service sets `LD_LIBRARY_PATH` for PostgreSQL subprocesses and extracts `pg/lib/` from APK assets. Runtime confirmation is still required.
- There is no GitHub Actions workflow in the baseline repository.
- The app embeds a prebuilt Go backend binary. Its web frontend is served by that binary; source-level English localization of the embedded frontend cannot be safely completed from this Android wrapper alone. Locate the exact upstream backend source/revision and preserve its build inputs before changing embedded UI text.
- Several Android Java classes and Android string resources contain Chinese user-facing messages. These need controlled localization with placeholder/format preservation and a compile check.

## Device risks to test

### 1. PostgreSQL and native linker
1. Confirm `assets/pg/lib/libpq.so` is a real non-empty ELF shared object, not a broken symlink or text pointer.
2. Inspect ELF machine, ELF class, SONAME, RPATH/RUNPATH, and every `DT_NEEDED` entry for `initdb`, `postgres`, `psql`, and `libpq.so`.
3. Verify all non-platform dependencies are shipped under `assets/pg/lib/` and that the Android linker can resolve them from the extracted private directory.
4. In the app, log the extracted file path, size, executable/readable flags, and library directory before starting `initdb`.
5. Preserve the original PostgreSQL binaries and data directory. Do not delete a valid existing database as a diagnostic shortcut.

### 2. Android 8 compatibility
- Keep Java bytecode and Android APIs compatible with API 26.
- Audit API-gated calls and permission behavior.
- Keep package ID `com.artex.mobile`, minSdk 24, and targetSdk 27 unless a verified technical reason requires a reviewed change.
- Verify foreground/background process lifecycle, notification behavior, local loopback WebView access, file chooser, camera permission, and backup/restore.

### 3. Low-memory operation
- Measure peak memory for PostgreSQL initialization, steady-state PostgreSQL + Go backend + WebView, and one representative tool.
- Avoid running optional diagnostics and Python package installation concurrently with the critical startup path on low-memory devices unless measurements show safe headroom.
- Check process exit codes and OOM/LMK symptoms. Never silently disable features to reduce memory.
- Treat the 160 MiB Go memory limit as a hypothesis to test against actual ARTEX workloads, not a proven safe setting.

### 4. Storage and mobile data
- Measure APK size, first extraction size, PostgreSQL initialized data size, Python footprint, tool downloads, and backup size.
- Check free space before extraction and before database initialization; fail with a clear message rather than a partial install.
- Keep optional tool downloads on demand and sequential; show size and progress where possible.
- Test interrupted downloads and resume/retry behavior on mobile data.

## Required verification before release

- GitHub Actions build succeeds from a clean checkout.
- APK signature and ZIP alignment verification pass.
- APK installs and launches on API 26.
- PostgreSQL initializes successfully from a clean app data directory.
- PostgreSQL restarts and reuses the initialized database without reinitializing it.
- Go backend listens on 127.0.0.1:8787 and WebView reaches the login page.
- Login, task creation, results, tool catalog/download, skills, scan shortcut, backup and restore are smoke-tested.
- At least one representative tool runs successfully.
- Peak memory and free storage are recorded on the target phone.
- No claim of Huawei runtime compatibility is made until a real device test or equivalent emulator/device evidence exists.

## Current status

This is an audit baseline and test plan, not a claim that the app has already been fixed or tested on the Huawei device.
