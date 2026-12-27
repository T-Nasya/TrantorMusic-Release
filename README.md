# Trantor Music — Release Downloads

This repository hosts public release packages for **Trantor Music** (V3 final, version 3.2.9). Source code is not included here.

## 3.2.9 — V3 final

- Installer: [TrantorMusic-3.2.9-win-x64-setup.exe](https://github.com/T-Nasya/TrantorMusic-Release/releases/download/v3.2.9/TrantorMusic-3.2.9-win-x64-setup.exe)
- SHA-256: `AF9EBF185B5C4C2B4FF2ED96145AB6BEDC5B0C2AFEDD4AA4A717A06A768CE952`
- Self-contained Windows x64 installer; includes the .NET 8 Desktop Runtime and bundled FFmpeg.
- Per-user installation to `%LOCALAPPDATA%\Programs\Trantor Music`; no administrator rights required.
- Includes a Start Menu shortcut and uninstaller.
- Silent install switches: `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`.
- First run starts with an empty library and default settings; no settings, cache, lyrics, or sample audio are included.

> **Signature status:** this installer is currently **unsigned**. Microsoft Store Win32 (EXE/MSI) submission requires the installer and application PE files to be signed with a trusted Authenticode certificate. Do not upload this unsigned EXE as the Package URL for Microsoft Store submission. For an MSIX submission, Microsoft re-signs the package after certification.
