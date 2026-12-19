# LineageOS 19.1 for Samsung Galaxy Tab E

![Android](https://img.shields.io/badge/Android-12L-3DDC84?logo=android&logoColor=white)
![LineageOS](https://img.shields.io/badge/LineageOS-19.1-167C80)
![Kernel](https://img.shields.io/badge/Kernel-3.10.108-blue)

An unofficial Android 12L port for the ARMv7 Samsung Galaxy Tab E 9.6, build `20261218212000`. Google Apps are outside this release.

## Final release

| Model | Required bootloader | Qualification | Downloads |
|---|---|---|---|
| SM-T560 (`gtelwifi`) | `T560XXU0APL1` | Final integrated manual smoke test passed | [ROM ZIP](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip) · [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip.sha256) |
| SM-T561 (`gtel3g`) | `T561XXU0APE2` | **Experimental, Wi-Fi only, final build hardware-untested** | [ROM ZIP](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip) · [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip.sha256) |

[Release notes](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218) · [All checksums](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SHA256SUMS.txt) · [Source reconstruction ZIP](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip) · [Source SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip.sha256)

On the final SM-T560, the maintainer confirmed the launcher grid, Camera Photo pinch-to-zoom, audio, keyboard, YouTube and Jellyfin playback, recovery reboot and the offline charging screen. Earlier patched RC1 qualification covered HDR, hardware H.264 recording, microphone audio, offline charging, Bluetooth speaker reconnect, GPS positioning and NetworkStack compatibility.

The Gralloc 2 preference reduced **average app launch latency by 59.7%** in repeatable SM-T560 patched RC1 A/B/A testing. The final build includes the qualified change. The final clean build was not separately benchmarked.

## Known limitations

- Both variants are userdebug builds using **permissive SELinux and public Android test keys**. Secure PIN, pattern and password enrollment is unsupported because a trusted Gatekeeper backend is unavailable.
- SM-T560 GPS positioning works, but the receiver reported a date **1,024 weeks behind** in GPSTest. SM-T561 GPS remains unverified on hardware.
- Bundled Camera Video zoom remains limited. Open Camera video zoom worked on SM-T560.
- Heavier apps and YouTube playback controls can stutter. Hardware decoding depends on the stream format.
- Two earlier SM-T560 charger-mode boots showed startup launcher ANRs. Normal reboot recovered. The screen recording notification thumbnail can be missing. Device-audio-only screen recording and adoptable-storage behavior on the final ZIP remain outside final qualification.

## Installation

1. Verify your exact model and bootloader. Shared TWRP builds can identify an SM-T560 as `gtel3g`. The SM-T560NU is outside this release.
2. Back up Boot, System, Data and shared files off-device. Keep verified rollback media.
3. Download the matching ZIP and compare its SHA-256. Use compatible TWRP.
4. For a clean install, use **Factory Reset**, which removes apps and settings. Flash the verified model ZIP and complete Setup Wizard. Stop if the installer rejects the bootloader or partition layout.

Host verification confirmed that both installers write Boot and System and preserve the existing recovery.

## Screenshots

| Android version | Android 12 Easter egg | Tablet taskbar |
|---|---|---|
| ![Android version](screenshots/03-android-version.png) | ![Android 12](screenshots/05-android-12-easter-egg.png) | ![Taskbar](screenshots/06-taskbar.png) |

## Archived previews

### Preview 2 — December 11, 2026

- [Download ROM ZIP](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-2/lineage-19.1-20261211-UNOFFICIAL-gtelwifi-preview2.zip)
- [SHA-256 checksum](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-2/lineage-19.1-20261211-UNOFFICIAL-gtelwifi-preview2.sha256)
- [Release notes](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/preview-2)

### Preview 1 — December 1, 2026

- [Download ROM ZIP](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/lineage-19.1-20261201-UNOFFICIAL-gtelwifi-preview1.zip)
- [Kernel source and configuration](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/gtelwifi-preview1-kernel-source.tar.gz)
- [SHA-256 checksums](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/SM-T560-preview1-SHA256SUMS.txt)
- [Hardware test results](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/SM-T560-preview1-test-results.txt)
- [Release notes](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/preview-1)

## Preview changelog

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

## Source code

The [final reconstruction archive](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip) contains the pinned checkout, patches and both device trees. Its README documents the separately sourced vendor inputs and build steps. A clean rebuild from the archive has not been performed.

### Preview 2 source repositories

- [Central manifest](https://github.com/Aleksa-1st/android_manifest_gtelwifi_preview2/tree/lineage-19.1-preview2) for the pinned checkout and build instructions.
- [GTELWIFI device tree](https://github.com/Aleksa-1st/android_device_samsung_gtelwifi/tree/lineage-19.1-preview2) with its full upstream commit history.
- [Linux 3.10.108 kernel patches](https://github.com/Aleksa-1st/android_kernel_samsung_gtel3g-preview2-patches/tree/lineage-19.1-preview2) for the pinned Samsung kernel.
- [SCX35 common tree patches](https://github.com/Aleksa-1st/android_device_samsung_scx35-common-preview2-patches/tree/lineage-19.1-preview2) for the pinned common device tree.
- [Vendor extraction](https://github.com/Aleksa-1st/android_vendor_samsung_gtelwifi-extraction/tree/lineage-19.1-preview2) for build definitions and instructions to obtain the required vendor files separately.

The full-history forks retain their original upstream commits. The source-only patch repositories contain the Preview 2 changes, and the manifest applies them to the exact upstream revisions.

### Build Preview 2 from the pinned sources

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

Please report reproducible bugs through [GitHub Issues](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/issues) or the project's XDA Developers discussion thread.

Include the following information:

- Exact device model.
- Bootloader version.
- TWRP version.
- ROM version and ZIP SHA-256.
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

This is an unofficial project and is not affiliated with Samsung or the official LineageOS project.

Installing custom firmware may result in data loss or an unusable device. Always maintain a working backup before flashing.

