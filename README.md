<div align="center">

# LineageOS 19.1 for Galaxy Tab E

**Android 12L for the Samsung Galaxy Tab E 9.6**

A community port built for everyday use on legacy Spreadtrum hardware.

![Android 12L](https://img.shields.io/badge/Android-12L-3DDC84?style=flat-square&logo=android&logoColor=white)
![LineageOS](https://img.shields.io/badge/LineageOS-19.1-167C80?style=flat-square&logo=lineageos&logoColor=white)
![Kernel](https://img.shields.io/badge/Linux-3.10.108-607D8B?style=flat-square&logo=linux&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-ARMv7-607D8B?style=flat-square)

[![Total release asset downloads](https://img.shields.io/github/downloads/Aleksa-1st/lineage-19.1-gtelwifi/total?style=flat-square&label=Total%20asset%20downloads&color=167C80)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases)
[![GitHub stars](https://img.shields.io/github/stars/Aleksa-1st/lineage-19.1-gtelwifi?style=flat-square&label=Stars&color=167C80)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/stargazers)
[![Open issues](https://img.shields.io/github/issues/Aleksa-1st/lineage-19.1-gtelwifi?style=flat-square&label=Issues&color=607D8B)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/issues)
![Maintenance](https://img.shields.io/badge/Status-Maintenance-2E7D66?style=flat-square)

**Final release · December 18, 2026**

[Downloads](#downloads) · [What's working](#whats-working) · [Performance](#performance) · [Installation](#installation) · [Source code](#source-code) · [XDA discussion](https://xdaforums.com/t/rom-12l-unofficial-preview-2-lineageos-19-1-for-samsung-galaxy-tab-e-9-6-wi-fi-sm-t560-gtelwifi.4810888/)

</div>

---

## About

The goal of this port is to give the Galaxy Tab E a modern, usable tablet experience — Android 12L multitasking, responsive everyday apps, working audio and hardware-accelerated media playback — without sacrificing more hardware functionality than necessary.

The SM-T560 and SM-T561 now share a unified development tree, with separate model-specific ROM packages.

> [!IMPORTANT]
> **SM-T560:** final integrated ZIP manually tested by the maintainer. **SM-T561:** experimental, Wi-Fi only, final ZIP not hardware-tested. These are unofficial builds, not security-hardened daily-driver releases.

## Downloads

<div align="center">

| SM-T560 · gtelwifi | SM-T561 · gtel3g |
| :---: | :---: |
| **Final · maintainer-tested** | **Experimental · Wi-Fi only** |
| `T560XXU0APL1` | `T561XXU0APE2` |
| [![Download SM-T560 ROM](https://img.shields.io/badge/Download-ROM_ZIP-167C80?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip) | [![Download SM-T561 ROM](https://img.shields.io/badge/Download-ROM_ZIP-607D8B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip) |
| [![T560 downloads](https://img.shields.io/github/downloads/Aleksa-1st/lineage-19.1-gtelwifi/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip?style=flat-square&displayAssetName=false&label=T560%20downloads&color=167C80)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218) | [![T561 downloads](https://img.shields.io/github/downloads/Aleksa-1st/lineage-19.1-gtelwifi/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip?style=flat-square&displayAssetName=false&label=T561%20downloads&color=607D8B)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218) |
| [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip.sha256) | [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip.sha256) |

[**Release notes**](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218) · [All SHA-256 checksums](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SHA256SUMS.txt) · [Previous releases](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases)

</div>

The individual ROM counters track downloads of the corresponding ZIP. The total counter includes all release assets, including checksums and sources; it is not a unique-install count.

Google Apps are not bundled. SM-T561 cellular connectivity, and SM-T560NU support, are outside this release.

## Screenshots

| Android version | Android 12 Easter egg | Tablet taskbar |
| :---: | :---: | :---: |
| ![Android version](screenshots/03-android-version.png) | ![Android 12 Easter egg](screenshots/05-android-12-easter-egg.png) | ![Tablet taskbar](screenshots/06-taskbar.png) |

*Development screenshots from the SM-T560.*

## Performance

### 59.7% lower average app launch latency

A repeatable A/B/A benchmark on patched SM-T560 RC1 compared the original Gralloc selection sequence with the compatible Gralloc 2 preference. The optimization avoids unnecessary waits for unsupported newer interfaces; the original fallback is retained.

| App | Original | Gralloc 2 preference¹ |
| :--- | ---: | ---: |
| Camera | 6.47 s | 2.58 s |
| Music | 6.33 s | 2.40 s |
| Settings | 7.50 s | 3.42 s |
| Files | 6.32 s | 2.34 s |
| **Overall average** | **6.65 s** | **2.68 s** |

¹ Average of the two optimized benchmark rounds, rounded. These are app-launch measurements, not rendering FPS or overall system speed. The final build includes the tested optimization but was not separately benchmarked.

The faster launch behavior is particularly noticeable when opening the keyboard and everyday apps. Compatible YouTube and Jellyfin video streams were usable in testing; heavier app interfaces can still stutter.

## What's working

The following describes **SM-T560 qualification**, including earlier component testing on patched RC1 and the final manual smoke test. It is not a hardware compatibility claim for the SM-T561.

| Area | Qualified functionality |
| :--- | :--- |
| System | Boot and Setup Wizard, tablet taskbar, rotation, split-screen, launcher grid and application installation |
| Connectivity | Wi-Fi, Bluetooth speaker playback and automatic reconnection, GPS positioning |
| Media | Hardware H.264 playback and encoding, compatible YouTube and Jellyfin playback |
| Camera | Front and rear photos, HDR, Photo pinch-to-zoom, video with microphone audio |
| Audio | Music, ringtone, alarm, notification and system sounds, microphone input |
| Power | Deep sleep and wake, offline charging, shutdown, reboot and recovery reboot |
| USB | ADB, screen capture over ADB and automatic USB reconnection after reboot |

The final SM-T560 manual smoke test specifically covered the launcher grid, Photo pinch-to-zoom, audio, keyboard, YouTube/Jellyfin playback, recovery reboot and offline charging screen. Earlier patched RC1 qualification covered HDR, hardware H.264 recording, microphone audio, net offline charge gain, Bluetooth reconnect, GPS positioning and NetworkStack.

## Final release highlights

- Unified SM-T560 / SM-T561 source and experimental Wi-Fi-only SM-T561 package.
- Faster application startup through model-gated Gralloc 2 preference.
- Integrated NetworkStack and clean-install compatibility fixes.
- Restored GPS daemon startup, SELinux service transition and NMEA processing.
- Restored hardware H.264 encoding and camera HDR compatibility.
- Fixed the Vorbis decoder alignment crash and legacy microphone HAL return value.
- Restored system sounds, camera recording and screen recording functionality.
- Working Photo pinch-to-zoom with a discrete, auto-hiding zoom control.
- Launcher grid customization, Bluetooth speaker reconnect and offline charging.
- Model-specific installer guards and recovery preservation.
- Matching public source reconstruction archive for both models.

## Known limitations

> [!WARNING]
> Both variants are userdebug builds with **permissive SELinux and public Android test keys**. Secure PIN, pattern and password enrollment is unavailable because a trusted Gatekeeper backend is missing. Do not use this ROM for security-sensitive tasks.

| Area | Limitation |
| :--- | :--- |
| GPS | SM-T560 positioning works, but the GPS receiver reported a date 1,024 weeks behind. SM-T561 GPS is unverified. |
| Camera | Bundled Camera Video zoom remains limited. Open Camera video zoom worked on SM-T560. |
| Media | Heavier apps and YouTube controls can stutter; hardware decoding depends on the stream. Hardware HEVC is unavailable. |
| Power | Earlier SM-T560 charger-mode boots occasionally produced a launcher ANR; a normal reboot recovered. |
| Recording | The notification thumbnail may be missing. Device-audio-only screen recording is not independently qualified. |
| Compatibility | Adoptable storage behavior on the final ZIP, GApps, USB OTG, automated OTA installation and sustained thermal/battery measurements require further testing. |
| SM-T561 | Final ZIP is hardware-untested. No cellular support. |

## Installation

1. Confirm the actual device model and bootloader. Shared TWRP builds may identify the SM-T560 as `gtel3g`; do not choose a ROM based only on that label.
2. Back up Boot, System, Data, EFS where available and all needed shared-storage files to another device. Keep verified rollback media.
3. Download the matching ZIP and its SHA-256 sidecar. Verify the checksum and use compatible TWRP (3.7.0_9-1 tested on SM-T560).
4. For a clean installation, perform **Factory Reset** in TWRP, which removes installed applications and settings. Flash only the verified ZIP for the actual model.
5. Stop if the installer rejects the bootloader or partition layout. Otherwise reboot and complete Setup Wizard.

Host verification confirmed both installers write Boot and System and preserve the existing recovery. The final SM-T560 ZIP was manually tested after a clean install; upgrade installation of the final release and operation of the final SM-T561 ZIP require further qualification.

## Build details

| Property | Value |
| :--- | :--- |
| ROM | Unofficial LineageOS 19.1 |
| Android | Android 12L / API 32 |
| Final build | `20261218212000` |
| Architecture | 32-bit ARMv7 |
| Kernel | Linux 3.10.108 |
| CPU frequency ceiling | SM-T560: 1.536 GHz · SM-T561: 1.3 GHz |
| Android security patch level (reported by build) | 2025-03-05 |
| Google Apps | Not included |
| SELinux | Permissive |
| Status | Final planned major release / maintenance |

## Source code

### Final release

[**Download source reconstruction bundle**](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip) · [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip.sha256)

The final archive contains pinned source revisions, 27 patches, both device trees and build documentation, including the out-of-manifest SM-T561 device tree. Its README explains the separately sourced vendor inputs. Proprietary inputs and private signing keys are excluded from the public archive. Archive verification passed; a fresh reconstruction build has not been performed.

<details>
<summary><b>Preview 2 source repositories &amp; build instructions</b></summary>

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

</details>

## Kernel development

Linux 4.9 was tested during the development of Preview 2. However, testing revealed several regressions:

- Delayed boot animation.
- USB reconnection issues after reboot.
- Inability to enter deep sleep.

For now, Linux 3.10.108 remains the preferred kernel because of its more reliable behavior on the tested device.

A newer kernel may be reconsidered once these regressions are resolved.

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

<details>
<summary><b>Preview 1 &amp; Preview 2 changelog</b></summary>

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

</details>

## Reporting bugs

Please report reproducible bugs through [GitHub Issues](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/issues) or [XDA Developers](https://xdaforums.com/t/rom-12l-unofficial-preview-2-lineageos-19-1-for-samsung-galaxy-tab-e-9-6-wi-fi-sm-t560-gtelwifi.4810888/).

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
- notnoelchannel — contributed hardware encoder restoration and compatibility suggestions.
- alilo alilo — testing and feedback on the earlier experimental SM-T561 build.
- All XDA members and testers who provided feedback.

## Development and testing

I used OpenAI Codex and ChatGPT to help develop, troubleshoot and document this port.

Hardware testing was performed on my own Samsung Galaxy Tab E SM-T560. Test results distinguish between checks performed on physical hardware and checks performed on the build host.

## Development status

The first preview was released on December 1, 2026. The final planned major release was published on December 18, 2026.

Development is now in maintenance. Reproducible bug reports and contributions are welcome; no newer Android version is currently planned.

[**Report an issue**](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/issues) · [XDA discussion](https://xdaforums.com/t/rom-12l-unofficial-preview-2-lineageos-19-1-for-samsung-galaxy-tab-e-9-6-wi-fi-sm-t560-gtelwifi.4810888/)

---

## Disclaimer

This is an unofficial project and is not affiliated with Samsung or the official LineageOS project.

Installing custom firmware may result in data loss or an unusable device. Always maintain a working backup before flashing.
