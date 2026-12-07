# BitSweep

> Portable, ultra-lightweight (~156 KB) Windows disk cleaner with a **Dracula Ultra-Dark pixel-art terminal** UI and **zero external dependencies**.

![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-BD93F9?style=flat-square&logo=windows)
![Runtime](https://img.shields.io/badge/.NET%20Framework-4.x%20Native-50FA7B?style=flat-square)
![Size](https://img.shields.io/badge/Binary-~156%20KB-8BE9FD?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-FF79C6?style=flat-square)
![Languages](https://img.shields.io/badge/UI-PT--BR%20%7C%20EN--US-FFB86C?style=flat-square)

---

## Overview

**BitSweep** is a single-file Windows cleaner written in **C# + WPF** targeting the built-in **.NET Framework 4.x** included with every Windows 10 and Windows 11 installation. It removes temporary files, caches, crash dumps, and logs while keeping your documents, logins, passwords, cookies, and browser history untouched — powered by direct Win32 APIs (`FindFirstFileExW`, `DeleteFileW`, `RemoveDirectoryW`) and parallel execution.

---

## Highlights

- **Zero dependencies**: no Python, no .NET 8+ runtime, and no installer required. Drop `BitSweep.exe` anywhere and run it.
- **Blazing fast**: parallel Win32 scanning across all Quick Clean categories completes in tens of milliseconds (~48 ms in local benchmarks) and cleans in a single pass with no redundant post-clean rescan.
- **Never blocks the UI**: hit `[ > RUN PURGE ]` immediately — if a background scan is still running, it cancels instantly and starts cleaning right away.
- **Dracula Ultra-Dark + Pixel-Art Terminal UI**: native in-memory pixel-art sprites (`NearestNeighbor`), `Consolas` monospace typography, subtle CRT header scanlines, blinking prompt cursor, pixel checkboxes, and a block-style progress bar.
- **Instant `PT-BR` / `EN-US` switcher**: toggle language live from the header button (`[ PT-BR ]` / `[ EN-US ]`) next to the Admin button with zero slowdown; preference is saved in `%APPDATA%\BitSweep\config.json`.
- **Two cleaning modes**:
  - **`[01] QUICK CLEAN`**: safe daily cleanup enabled by default.
  - **`[02] ADVANCED MODE`**: optional system/dev extras (unchecked by default) plus **Custom Directories** persisted in `%APPDATA%\BitSweep\config.json`.
- **Safety by design**:
  - Preserves personal documents, passwords, logins, extensions, and browsing history.
  - Skips symlinks and directory junctions (`FILE_ATTRIBUTE_REPARSE_POINT`) so it never traverses outside target directories.
  - Blocks adding protected OS or user root directories (`C:\`, `Windows`, `System32`, `Program Files`, `ProgramData`, `%USERPROFILE%`, `Desktop`, `Documents`, `Downloads`, `OneDrive`, `AppData`, etc.).
  - Requires explicit confirmation before purging any custom folder.
  - Optional `[ SUDO :: ADMIN ]` button to elevate privileges when cleaning protected Windows directories.

---

## What BitSweep Cleans

### `[01] QUICK CLEAN` (default)

| Category | Targets included |
| :--- | :--- |
| **Temp Files, Dumps & Logs** | `%TEMP%`, `Windows\Temp`, `LocalLow\Temp`, `CrashDumps`, `SquirrelTemp`, `WER` (`ReportArchive` / `ReportQueue` in user & `ProgramData`), `INetCache\IE`, `Content.IE5`, `Windows\Minidump`, `Windows\LiveKernelReports`, OneDrive logs |
| **Browser Caches** | Chrome, Edge, Brave, Vivaldi, Opera, Opera GX & Firefox (`Cache`, `Code Cache`, `GPUCache`, `Dawn*Cache`, `ShaderCache`, `Media Cache`, `Service Worker`, `Crashpad\reports`, `cache2`, `startupCache`) |
| **App Caches & Logs** | VS Code (`+ CachedExtensionVSIXs`), Cursor, Discord, Spotify (`Storage` & `Data`), Microsoft Teams, Obsidian, Slack, Notion, Postman, Steam (`htmlcache`), Epic Games Launcher, EA Desktop, Battle.net & Zoom logs |
| **GPU Shaders & Dev Packages** | DirectX (`D3DSCache`), NVIDIA (`DXCache`, `GLCache`, `OptixCache`), AMD (`DxCache`, `GLCache`, `VkCache`), Intel (`ShaderCache`), `Mesa_shader_cache`, `pip`, `uv`, `npm-cache`, `NuGet`, `Yarn` & `go-build` |
| **Windows Recycle Bin** | Silently empties the Recycle Bin across all drives (`SHEmptyRecycleBinW`) |

### `[02] ADVANCED MODE` (optional extras, unchecked by default)

- **Windows Update Cache** (`Windows\SoftwareDistribution\Download`) *(may require Admin Mode)*
- **Delivery Optimization Cache** (`DeliveryOptimization\Cache`) *(may require Admin Mode)*
- **Windows Prefetch** (`Windows\Prefetch`) *(may require Admin Mode)*
- **System Maintenance Logs** (`Windows\Logs\CBS` & `Windows\Logs\DISM`) *(may require Admin Mode)*
- **Explorer Thumbnails & Icon Cache** (`thumbcache_*.db` & `iconcache_*.db` only)
- **User Global Cache** (`%USERPROFILE%\.cache`)
- **Heavy Build Caches** (`.gradle\caches`, `.cargo\registry\cache`, `pnpm\store`)
- **Custom Directories** added by the user via `[ + ADD FOLDER ]`

---

## Quick Start

1. Download **`BitSweep.exe`** from the [Releases](../../releases) page.
2. Double-click `BitSweep.exe`.
3. Pick **`[01] QUICK CLEAN`** or **`[02] ADVANCED MODE`**, toggle **`[ PT-BR ]` / `[ EN-US ]`** if desired, and click **`[ > RUN PURGE ]`**.
4. Click **`[ LOG ]`** after completion to inspect per-category space freed and disk delta.

> **Tip**: to clean protected Windows system caches (such as `SoftwareDistribution\Download` or `Prefetch`), click **`[ SUDO :: ADMIN ]`** in the top-right header.

---

## Building from Source (No SDK Required)

Windows 10 and 11 already ship the `.NET Framework 4.x` C# compiler (`csc.exe`). To build `BitSweep.exe` from source:

```bat
build.bat
```

The standalone executable will be generated at `dist\BitSweep.exe`.

---

## Non-Destructive Diagnostic Flags

`BitSweep.exe` includes built-in CLI verification flags that **do not touch your real directories**:

```bat
BitSweep.exe --self-test "%TEMP%\bitsweep_selftest.log"
BitSweep.exe --gui-smoke "%TEMP%\bitsweep_guismoke.log"
BitSweep.exe --bench-scan "%TEMP%\bitsweep_bench.log"
```

- `--self-test`: validates protected-path rejection, wildcard-filtered cleanup, read-only & locked-file handling inside an isolated temporary directory.
- `--gui-smoke`: instantiates the WPF window, loads pixel-art sprites, and exercises mode & `PT-BR`/`EN-US` language switching off-screen.
- `--bench-scan`: benchmarks parallel read-only scan latency across all 5 Quick Clean categories.

---

## Repository Structure

```text
BitSweep/
├── BitSweep.cs         # Single-file source (Win32 engine + WPF UI + pixel-art sprites + i18n)
├── BitSweep.ico        # Multi-resolution pixel-art trash icon (16, 32, 48, 256 px)
├── build.bat           # Zero-SDK build script using built-in Windows csc.exe
├── README.md
└── RELEASE_NOTES.md
```
