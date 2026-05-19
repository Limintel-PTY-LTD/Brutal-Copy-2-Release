# Brutal Copy 2

A high-throughput Windows file copy, move, and verify utility from [Limintel](https://limintel.com).

This repository is the public release channel for Brutal Copy 2. Source code lives elsewhere; installers ship here.

## Download

The latest installer is on the [Releases page](https://github.com/Limintel-PTY-LTD/Brutal-Copy-2-Release/releases/latest).

Grab `BrutalCopy2-Setup-<version>.exe` and run it. Windows will prompt for administrator rights — the installer writes to `C:\Program Files\Limintel\Brutal Copy 2`, registers the Explorer shell extension, and creates an Add/Remove Programs entry, all of which need elevation.

## What it is

Brutal Copy 2 is a complete file-operations utility for Windows. The core engine is built on direct NT API calls for directory enumeration, overlapped I/O for transfers, and content-level hash verification on the destination after writes hit disk.

Headline features:

- **Verify-before-trust.** Cross-volume copies re-read the destination through `FILE_FLAG_NO_BUFFERING` (bypassing the OS cache) and compare its hash against the source hash. Mismatches are surfaced in the operation report.
- **Multiple hash modes.** SHA256, SHA384, SHA512, SHA1, MD5, Blake3, CRC32, CRC32C, or none. Blake3 for speed, SHA256 for backup-grade integrity.
- **Same-volume moves are atomic renames** (NTFS MFT directory-entry update, no data movement).
- **Locked-file handling** via VSS (Volume Shadow Copy) so open files can still be copied.
- **Recovery checkpoints.** Power loss or crash mid-copy: restart the operation and resume from where it left off.
- **Shell integration.** Right-click in Explorer to copy, move, hash, secure-delete, properties, and more.
- **Scripting engine.** BCS, a small domain-specific language for repeatable file-operation workflows.
- **AI pipeline.** Rule-based routing of file sets through a transformation pipeline (paid feature; details in-app).
- **Power tools.** Disk space analyzer, duplicate finder, file hasher, secure delete, symlink manager, folder snapshots, file unlocker, hash verifier, batch renamer, metadata editor.

## System requirements

- Windows 10 (build 19041+) or Windows 11, x64.
- .NET 8 Desktop Runtime ([Microsoft download](https://dotnet.microsoft.com/download/dotnet/8.0/runtime)). The installer will prompt if it's missing.
- ~80 MB disk space for the application; additional space for operation logs and recovery checkpoints.
- Administrator rights to install (writes to `Program Files` and registers shell extensions).

Older Windows versions (8.1 and earlier) and 32-bit Windows are not supported.

## Installation

1. Download the latest `BrutalCopy2-Setup-<version>.exe` from the [Releases page](https://github.com/Limintel-PTY-LTD/Brutal-Copy-2-Release/releases/latest).
2. Run the installer. Approve the UAC prompt.
3. Follow the wizard. Defaults are sensible for most users; advanced options (custom install path, opt-out of shell integration, opt-out of Start Menu shortcut) are available.
4. Launch Brutal Copy 2 from the Start Menu, desktop shortcut, or by right-clicking files in Explorer.

### A note on the publisher warning

Until our code-signing certificate is in place, the installer is unsigned. Windows SmartScreen may show a "Windows protected your PC" prompt on first launch — click "More info" then "Run anyway" to proceed. UAC will display "Unknown publisher" for the same reason. Signed builds will land in a future release.

## Updates

Brutal Copy 2 checks the [Releases page](https://github.com/Limintel-PTY-LTD/Brutal-Copy-2-Release/releases/latest) on startup (this can be disabled in Settings → General). When a newer version is available, the **Check for Updates** window in Help offers a one-click download-and-install.

The update flow waits for the running Brutal Copy 2 to exit, uninstalls the previous version, installs the new one preserving your shell-integration and shortcut preferences, and relaunches the application.

## Reporting issues

For bug reports and feature requests, please use the [Issues tab](https://github.com/Limintel-PTY-LTD/Brutal-Copy-2-Release/issues) on this repository.

When reporting a bug, include:

- The version of Brutal Copy 2 (visible in Settings → About).
- Your Windows version and build (`winver`).
- A clear description of what you did, what you expected, and what actually happened.
- The contents of the operation log if relevant (Settings → Logging → open log folder).

## License and legal

Brutal Copy 2 is © Limintel PTY LTD. All rights reserved.

The application is commercial software. The installer in this repository is the official distribution channel; please do not redistribute. License terms are presented during installation and available in-app via Settings → About → License.

## Contact

- Website: [limintel.com](https://limintel.com)
- Issues: [GitHub Issues on this repo](https://github.com/Limintel-PTY-LTD/Brutal-Copy-2-Release/issues)
