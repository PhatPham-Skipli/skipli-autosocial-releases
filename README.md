# Skipli AutoSocial — Official Releases

Official binary distribution and auto-update repository for **Skipli AutoSocial**, a cross-platform desktop application for multi-account Facebook management, AI-assisted content creation, and automated marketing workflows.

> **Note:** This repository hosts **compiled installers and release metadata only** (`.exe`, `.dmg`, `.zip`, `.blockmap`, `latest.yml`, `latest-mac.yml`). Application source code is private and proprietary.

---

## Download

Get the latest installers from the **[Releases](https://github.com/PhatPham-Skipli/skipli-autosocial-releases/releases)** page:

- **Latest Stable Release:** [Download Latest](https://github.com/PhatPham-Skipli/skipli-autosocial-releases/releases/latest)
- **All Releases (including Beta / Pre-release):** [Browse All Releases](https://github.com/PhatPham-Skipli/skipli-autosocial-releases/releases)

### Available Packages

| Platform | Package | Format | Auto-Update | Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Windows (x64)** | `Skipli-AutoSocial-Setup-<version>-x64.exe` | NSIS Installer | Supported | **Recommended.** Supports differential in-app updates (`.blockmap`). |
| **Windows (x64)** | `Skipli-AutoSocial-Portable-<version>-x64.exe` | Portable | Manual | No installation required; download newer releases manually. |
| **macOS (Apple Silicon / Intel)** | `Skipli-AutoSocial-<version>-<arch>.dmg` | Disk Image | Manual | Drag **Skipli AutoSocial** into your **Applications** folder. |
| **macOS (Archive)** | `Skipli-AutoSocial-<version>-<arch>-mac.zip` | ZIP Archive | Manual | Extract and launch directly. |

---

## Installation Notes

### Windows
1. Download `Skipli-AutoSocial-Setup-<version>-x64.exe` from the latest release.
2. Run the installer and follow the setup wizard.
3. If Windows Defender SmartScreen displays a prompt on first launch, click **More info → Run anyway**.

### macOS
1. Download the `.dmg` matching your Mac (`arm64` for Apple Silicon M1/M2/M3/M4, or `x64` for Intel).
2. Open the `.dmg` and drag **Skipli AutoSocial** to the **Applications** folder.
3. If macOS blocks the app on first launch, right-click the app in **Applications** and choose **Open**, or allow it under **System Settings → Privacy & Security**.

---

## Automatic Updates

- **Windows Setup (NSIS)** builds automatically check this repository on startup and periodically in the background.
- When a new version is available, you can review the release notes, download the delta update inside the app, and choose when to **Restart & Install** so active automation tasks are never interrupted unexpectedly.
- **Portable** and **macOS** builds automatically notify you when a newer version is published and provide a one-click link to this Releases page.

---

## System Requirements

| Requirement | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit) / macOS 12 Monterey+ | Windows 11 (64-bit) / macOS 14 Sonoma+ |
| **CPU** | Intel Core i3 / AMD Ryzen 3 / Apple M1 | Intel Core i7 / AMD Ryzen 7 / Apple M-series |
| **RAM** | 4 GB | 16 GB (for 10+ concurrent browser profiles) |
| **Storage** | 2 GB free space | 5 GB free SSD space |
| **Display** | 1280 × 720 | 1920 × 1080 or higher |

---

## License & Support

© Skipli Team. All rights reserved. Skipli AutoSocial is proprietary software; redistribution or reverse engineering without authorization is prohibited.

For technical assistance, contact **support@skipli.com**.
