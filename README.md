# LineageOS 19.1 for Samsung Galaxy Tab E

![Android](https://img.shields.io/badge/Android-12L-3DDC84?logo=android&logoColor=white)
![LineageOS](https://img.shields.io/badge/LineageOS-19.1-167C80)
![Kernel](https://img.shields.io/badge/Kernel-3.10.108-blue)
![Status](https://img.shields.io/badge/Status-Experimental-orange)
![Downloads](https://img.shields.io/github/downloads/NikeDudeeGAMER/lineage-19.1-gtelwifi/total)
![Release](https://img.shields.io/github/v/release/NikeDudeeGAMER/lineage-19.1-gtelwifi?include_prereleases)

An unofficial LineageOS 19.1 port bringing Android 12L to the Samsung Galaxy Tab E 9.6 Wi-Fi (SM-T560).

The goal of this project is to extend the usability of the Galaxy Tab E while maintaining reasonable performance and hardware compatibility.

**This project is currently in experimental development and is not recommended as a stable daily driver.**

## Device compatibility

| Specification | Details |
|---|---|
| Device | Samsung Galaxy Tab E 9.6 Wi-Fi |
| Model | SM-T560 |
| Codename | gtelwifi |
| Required bootloader | T560XXU0APL1 |
| Architecture | ARMv7 (32-bit) |
| Android version | Android 12L |
| API level | 32 |
| ROM | LineageOS 19.1 |
| Kernel | Linux 3.10.108 |
| Experimental CPU ceiling | 1.536 GHz |
| Tested recovery | TWRP 3.7.0_9-1 |
| Google Apps | Not included |
| Development status | Experimental |

> **Warning:** The SM-T561 and SM-T560NU are not supported. Shared TWRP builds may identify the SM-T560 as `gtel3g`. Always verify your actual device model before installation.

## Screenshots

| Android version | Android 12 Easter egg | Tablet taskbar |
|---|---|---|
| ![Android version](screenshots/03-android-version.png) | ![Android 12](screenshots/05-android-12-easter-egg.png) | ![Taskbar](screenshots/06-taskbar.png) |

## Hardware and feature status

The following results are based on testing performed on my own SM-T560 across development builds.

| Feature | Status |
|---|---|
| System boot | Working |
| Android 12L taskbar | Working |
| Split-screen multitasking | Working |
| Screen rotation | Working |
| Wi-Fi | Working, stability issues remain |
| Front and rear camera previews | Working |
| Photo capture | Working |
| Internal photo storage | Working |
| Hardware H.264 decoding | Working |
| Jellyfin playback | Tested |
| Deep sleep | Working |
| Wake from deep sleep | Working |
| USB ADB | Working |
| USB reconnection | Working |
| Developer Options | Working during testing |
| Application installation | Working during testing |
| Setup Wizard | Requires further testing |
| Bluetooth | Not fully working |
| GPS | Not working |
| Hardware HEVC decoding | Not working |
| Camera video recording | Untested |
| USB OTG | Requires further testing |
| MTP | Requires further testing |
| Headphone output | Untested |
| Offline charging | Untested |

## Downloads

### Preview 2 — December 11, 2026

**Latest experimental release**

- [Download ROM ZIP](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/download/preview-2/lineage-19.1-20261211-UNOFFICIAL-gtelwifi-preview2.zip)
- [SHA-256 checksum](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/download/preview-2/lineage-19.1-20261211-UNOFFICIAL-gtelwifi-preview2.sha256)
- [Release notes](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2)

### Preview 1 — December 1, 2026

- [Download ROM ZIP](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/download/preview-1/lineage-19.1-20261201-UNOFFICIAL-gtelwifi-preview1.zip)
- [Kernel source and configuration](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/download/preview-1/gtelwifi-preview1-kernel-source.tar.gz)
- [SHA-256 checksums](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/download/preview-1/SM-T560-preview1-SHA256SUMS.txt)
- [Hardware test results](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/download/preview-1/SM-T560-preview1-test-results.txt)
- [Release notes](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-1)

## Changelog

### Preview 2

- Fixed camera photo saving to internal storage without an SD card.
- Fixed Setup Wizard welcome screen button layout.
- Fixed Developer Options timing out due to a missing vendor logging service.
- Improved native library extraction reliability during application installation.
- Verified deep sleep and resume functionality.
- Verified automatic USB reconnection after reboot.
- Successfully tested upgrading using the exact published ZIP through TWRP.
- Retained Linux 3.10.108 and the experimental 1.536 GHz CPU frequency step.

### Preview 1

- Initial public development preview.
- Android 12L / LineageOS 19.1.
- Tablet taskbar and split-screen support.
- Hardware-accelerated H.264 playback.
- Linux 3.10.108.
- 384 MiB zRAM.
- Experimental 1.536 GHz CPU frequency ceiling.

## Kernel development

Linux 4.9 was tested during the development of Preview 2. However, testing revealed several regressions:

- Delayed boot animation.
- USB reconnection issues after reboot.
- Inability to enter deep sleep.

For now, Linux 3.10.108 remains the preferred kernel because of its more reliable behavior on the tested device.

A newer kernel may be reconsidered once these regressions are resolved.

## Installation

**Back up your data before proceeding.**

1. Verify that your device is an SM-T560 with bootloader `T560XXU0APL1`.
2. Back up your personal files and current installation using TWRP.
3. Download the ROM ZIP and verify its SHA-256 checksum.
4. Copy the ZIP to an external microSD card.
5. Boot into TWRP recovery.
6. Select **Install** and flash the downloaded ZIP.
7. Reboot into the system after successful installation.

Upgrading to Preview 2 has been verified on my own SM-T560 using TWRP 3.7.0_9-1.

Clean installation, migration from other ROMs and full backup restoration using the exact Preview 2 ZIP require further testing.

## Known issues

- GPS daemon fails to start due to a missing `SSLv3_client_method` symbol.
- Bluetooth functionality is incomplete.
- Wi-Fi stability requires further testing.
- Occasional UI stuttering and slow application launches.
- Hardware HEVC decoding is unavailable.
- Setup Wizard loop reported on Preview 1 requires further verification.
- USB OTG stability requires additional testing.
- Battery life and sustained thermal behavior are not fully verified.
- Preview 1 used permissive SELinux and public Android test keys.

## Development goals

- [ ] Improve Setup Wizard reliability.
- [ ] Fix Bluetooth functionality.
- [ ] Improve Wi-Fi stability.
- [ ] Investigate GPS compatibility.
- [ ] Improve UI responsiveness.
- [ ] Verify USB OTG and MTP functionality.
- [ ] Perform extended battery and thermal testing.
- [ ] Verify clean installation and backup restoration.
- [ ] Publish the complete modified device trees and ROM patches.
- [ ] Investigate newer kernel compatibility.

## Source code

### Preview 2 source repositories

- [Central manifest](https://github.com/Aleksa-1st/android_manifest_gtelwifi_preview2/tree/lineage-19.1-preview2) for the pinned checkout and build instructions.
- [GTELWIFI device tree](https://github.com/Aleksa-1st/android_device_samsung_gtelwifi/tree/lineage-19.1-preview2) with its full upstream commit history.
- [Linux 3.10.108 kernel patches](https://github.com/Aleksa-1st/android_kernel_samsung_gtel3g-preview2-patches/tree/lineage-19.1-preview2) for the pinned Samsung kernel.
- [SCX35 common tree patches](https://github.com/Aleksa-1st/android_device_samsung_scx35-common-preview2-patches/tree/lineage-19.1-preview2) for the pinned common device tree.
- [Vendor extraction](https://github.com/Aleksa-1st/android_vendor_samsung_gtelwifi-extraction/tree/lineage-19.1-preview2) for build definitions and instructions to obtain the required vendor files separately.

The full-history forks retain their original upstream commits. The source-only patch repositories contain the Preview 2 changes, and the manifest applies them to the exact upstream revisions.

### Build from the pinned sources

Use a fresh directory on a Linux filesystem. Follow the central manifest README for the host prerequisites, pinned ARM GCC toolchain, and vendor file setup.

```sh
mkdir -p ~/gtelwifi-preview2
cd ~/gtelwifi-preview2
repo init -u https://github.com/Aleksa-1st/android_manifest_gtelwifi_preview2.git \
  -b refs/heads/lineage-19.1-preview2 -m default.xml \
  --partial-clone --no-clone-bundle --groups=default,-darwin
repo sync -c --no-tags --fail-fast -j4
python3 .repo/manifests/tools/apply-overlays.py "$PWD"
```

After setting up the pinned toolchain and vendor files, build the Wi-Fi model.

```sh
source build/envsetup.sh
lunch lineage_gtelwifi-userdebug
m bacon
```

A fresh build from these published repositories remains unverified.

### Source archive

The Preview 2 source reconstruction bundle is publicly available.

- [Download Preview 2 source bundle](../../releases/download/preview-2/gtelwifi-preview2-source.tar.gz)
- [Source bundle SHA-256](../../releases/download/preview-2/gtelwifi-preview2-source.tar.gz.sha256)
- [Complete kernel source and configuration](../../releases/download/preview-1/gtelwifi-preview1-kernel-source.tar.gz)

The bundle contains:

- 1,141 pinned upstream revisions.
- An inventory of 174 modified source paths.
- Device and framework patches.
- Linux 3.10.108 kernel configuration.
- Vendor extraction instructions.
- Build and packaging documentation.

Proprietary binaries and private signing keys are excluded.

Patch application has been verified. A fresh compilation and hardware test from the published bundle remain unverified.

## Reporting bugs

Please report reproducible bugs through [GitHub Issues](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/issues) or the project's XDA Developers discussion thread.

Include the following information:

- Exact device model.
- Bootloader version.
- TWRP version.
- ROM preview version.
- Installation method.
- Description of the issue.
- Steps to reproduce.
- Logcat or recovery logs, when available.

Remove any personal information before uploading logs.

## Credits

- [LineageOS](https://github.com/LineageOS) — Android ROM project.
- [Samsung/Spreadtrum kernel contributors](https://github.com/gtel3g/android_kernel_samsung_gtel3g) — upstream kernel development.
- [A404](https://github.com/A404-0/kernel_source_samsung_gtel3g) — kernel work and CPU frequency table.
- [Pedro](https://github.com/pedrocarvs26-ops/android_kernel_samsung_sc7730se-4.9) — experimental Linux 4.9 kernel source.
- All XDA members and testers who provided feedback.

## Development and testing

I used OpenAI Codex and ChatGPT to help develop, troubleshoot and document this port.

Hardware testing was performed on my own Samsung Galaxy Tab E SM-T560. Test results distinguish between checks performed on physical hardware and checks performed on the build host.

## Disclaimer

This is an unofficial, experimental project and is not affiliated with Samsung or the official LineageOS project.

Installing custom firmware may result in data loss or an unusable device. Always maintain a working backup before flashing.
