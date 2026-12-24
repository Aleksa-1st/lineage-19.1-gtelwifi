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

[Downloads](#downloads) · [Installation](#installation) · [What's working](#whats-working) · [Known limitations](#known-limitations) · [Source code](#source-code) · [XDA discussion](https://xdaforums.com/t/rom-12l-unofficial-final-lineageos-19-1-for-samsung-galaxy-tab-e-9-6-sm-t560-sm-t561-sm-t561y.4810888/)

</div>

---

## Supported devices

| Model | Codename | Required bootloader | Status |
| :--- | :--- | :--- | :--- |
| SM-T560 | `gtelwifi` | `T560XXU0APL1` | Final · Maintainer-tested |
| SM-T561 | `gtel3g` | `T561XXU0APE2` | Experimental · Wi-Fi only · Final build hardware-untested |
| SM-T561Y | `gtel3g` | `T561YXXU0AQA1` | Experimental · Wi-Fi only · One user report of a working boot, Bluetooth unstable |

The SM-T560NU and other unlisted variants are not supported.

> [!IMPORTANT]
> These are unofficial builds with **permissive SELinux and public test keys**. Do not use them for security-sensitive tasks.

## Downloads

<div align="center">

| SM-T560 · gtelwifi | SM-T561 / SM-T561Y · gtel3g |
| :---: | :---: |
| **Final · December 18, 2026** | **Experimental Installer r1 · December 20, 2026** |
| [![Download SM-T560 ROM](https://img.shields.io/badge/Download-ROM_ZIP-167C80?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip) | [![Download experimental ROM](https://img.shields.io/badge/Download-Experimental_r1-607D8B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-sm-t561y-experimental-r1) |
| [![T560 downloads](https://img.shields.io/github/downloads/Aleksa-1st/lineage-19.1-gtelwifi/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip?style=flat-square&displayAssetName=false&label=T560%20downloads&color=167C80)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218) | [![r1 asset downloads](https://img.shields.io/github/downloads/Aleksa-1st/lineage-19.1-gtelwifi/lineage-19.1-sm-t561y-experimental-r1/total?style=flat-square&label=r1%20asset%20downloads&color=607D8B)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-sm-t561y-experimental-r1) |
| [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtelwifi-final.zip.sha256) | [Release notes and SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-sm-t561y-experimental-r1) |

[**Final release notes**](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218) · [All releases](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases)

</div>

**r1 SHA-256:**

```text
92e3f34be04221334244b22625165e0187d5017dd2c8ff79a5fa200d76a1867a
```

<details>
<summary><b>Original SM-T561 package (December 18)</b></summary>

- [Download ROM](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip)
- [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip.sha256)

[![Original T561 downloads](https://img.shields.io/github/downloads/Aleksa-1st/lineage-19.1-gtelwifi/lineage-19.1-final-20261218/lineage-19.1-20261218-UNOFFICIAL-gtel3g-experimental-wifi-only-untested.zip?style=flat-square&displayAssetName=false&label=Original%20T561%20downloads&color=607D8B)](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/lineage-19.1-final-20261218)

If you already installed this successfully, you do not need r1. It changes installer compatibility only.

</details>

Download counters are not unique installs, and totals include checksums and source archives. Google Apps are not bundled.

## Installation

> [!WARNING]
> Flashing can cause data loss or an unusable device. For SM-T561 and SM-T561Y, have reliable recovery access and a verified way to roll back first.

1. Confirm your actual model and bootloader. Shared TWRP may identify the SM-T560 as `gtel3g`, so do not choose a ROM by that label.
2. Back up Boot, System, Data, EFS where available and your shared storage to another device.
3. Download the matching ZIP and verify its SHA-256.
4. Use a compatible TWRP (3.7.0_9-1 was tested on SM-T560).
5. For a clean installation, perform **Factory Reset**. This removes apps and settings.
6. Install the verified ZIP.
7. If the installer rejects the bootloader or partition layout, stop. Do not bypass the checks.
8. Reboot and complete Setup Wizard.

The installers write only Boot and System and keep your recovery. The final SM-T560 ZIP was tested after a clean installation; upgrades need more testing. Test without GApps or other modifications first.

## Screenshots

| Android version | Android 12 Easter egg | Tablet taskbar |
| :---: | :---: | :---: |
| ![Android version](screenshots/03-android-version.png) | ![Android 12 Easter egg](screenshots/05-android-12-easter-egg.png) | ![Tablet taskbar](screenshots/06-taskbar.png) |

*Development screenshots from the SM-T560.*

## What's working

This describes **SM-T560 qualification** only, including component tests on patched RC1 and the final manual smoke test.

| Area | Qualified functionality |
| :--- | :--- |
| System | Boot, Setup Wizard, taskbar, rotation, split-screen, launcher grid, app installation |
| Connectivity | Wi-Fi, Bluetooth speaker playback and reconnection, GPS positioning |
| Media | Hardware H.264 playback and encoding, compatible YouTube and Jellyfin streams |
| Camera | Front and rear photos, HDR, Photo pinch-to-zoom, video with microphone audio |
| Audio | Music, ringtone, alarm, notification and system sounds, microphone |
| Power | Deep sleep and wake, offline charging, shutdown, reboot, reboot to recovery |
| USB | ADB, screen capture over ADB, reconnection after reboot |

The final smoke test covered the launcher grid, Photo zoom, audio, keyboard, YouTube/Jellyfin, recovery reboot and the offline charging screen. Earlier RC1 tests covered HDR, H.264 recording, microphone, net offline charge gain, Bluetooth reconnect, GPS and NetworkStack.

## Performance

**59.7% lower average app launch latency** in a repeatable A/B/A benchmark on patched SM-T560 RC1. Preferring the compatible Gralloc 2 interface avoids waiting on unsupported newer ones, with the original fallback retained.

| App | Original | Gralloc 2 preference¹ |
| :--- | ---: | ---: |
| Camera | 6.47 s | 2.58 s |
| Music | 6.33 s | 2.40 s |
| Settings | 7.50 s | 3.42 s |
| Files | 6.32 s | 2.34 s |
| **Average** | **6.65 s** | **2.68 s** |

¹ Average of two optimized rounds, rounded. This measures app launches, not FPS or overall speed. The final build includes the change but was not benchmarked separately.

## Known limitations

| Area | Limitation |
| :--- | :--- |
| Security | Secure PIN, pattern and password enrollment is unavailable (no trusted Gatekeeper backend). |
| GPS | SM-T560 positioning works, but the reported date is 1,024 weeks behind. Unverified on experimental models. |
| Camera | Bundled Camera video zoom is limited. Open Camera zoom worked on SM-T560. |
| Media | Heavy apps and YouTube controls can stutter. Decoding depends on the stream; no hardware HEVC. |
| Power | Earlier charger-mode boots occasionally caused a launcher ANR; a reboot recovered. One user reports an offline charging freeze with GApps, Magisk and a dm-verity disabler; cause unconfirmed. |
| Recording | Notification thumbnail may be missing. Device-audio-only recording is not independently qualified. |
| Compatibility | Adoptable storage, GApps, USB OTG, automated OTA and long-term thermals and battery need testing. |
| SM-T561 | Final ZIP is hardware-untested. No cellular. |
| SM-T561Y | Limited testing (one user). Bluetooth disconnects reported. No cellular. |

GApps, Magisk and other boot-image modifications are not part of the qualified baseline.

## Build details

| Property | Value |
| :--- | :--- |
| ROM | Unofficial LineageOS 19.1, Android 12L (API 32) |
| Final build | `20261218212000` |
| Architecture | 32-bit ARMv7 |
| Kernel | Linux 3.10.108 |
| CPU ceiling | SM-T560: 1.536 GHz · SM-T561/T561Y: 1.3 GHz |
| Security patch level (reported by build) | 2025-03-05 |
| SELinux | Permissive |

**Why not Linux 4.9?** It was tested during Preview 2 and caused delayed boot animation, USB reconnection issues after reboot and no deep sleep. It may be reconsidered if those are resolved.

## Changelog

<details>
<summary><b>Experimental Installer r1 · December 20, 2026</b></summary>

- Added experimental SM-T561Y installer compatibility; kept SM-T561.
- Compared stock firmware, including all 30 PIT partition records and 12 stock DTBs. Partition layouts and most libraries match; camera HAL and modem differ.
- Preserved all six installer partition checks.
- Boot and System payloads are byte-for-byte unchanged.
- Verified ZIP integrity, OTA signing and payload hashes.
- Passed 784 host-side identity and bootloader test cases.
- Preserved the December 18 assets.
- No compilation or physical SM-T561Y testing was done before release.

</details>

<details>
<summary><b>Final · December 18, 2026</b></summary>

- Unified SM-T560 / SM-T561 source and an experimental Wi-Fi-only SM-T561 package.
- Faster app startup through model-gated Gralloc 2 preference.
- Integrated NetworkStack and clean-install fixes.
- Restored GPS daemon startup, SELinux service transition and NMEA processing.
- Restored hardware H.264 encoding and camera HDR.
- Fixed the Vorbis decoder alignment crash and legacy microphone HAL return value.
- Restored system sounds, camera recording and screen recording.
- Added Photo pinch-to-zoom with an auto-hiding control.
- Launcher grid customization, Bluetooth speaker reconnect and offline charging.
- Model-specific installer guards and recovery preservation.
- Published the matching source reconstruction archive.

</details>

<details>
<summary><b>Preview 2 · December 11, 2026</b></summary>

- Fixed photo saving without an SD card, the Setup Wizard welcome layout and Developer Options timing out (missing vendor logging service).
- Improved native library extraction during app installs.
- Verified deep sleep, resume and USB reconnection after reboot.
- Tested upgrading with the published ZIP through TWRP.
- Kept Linux 3.10.108 and the experimental 1.536 GHz step.

</details>

<details>
<summary><b>Preview 1 · December 1, 2026</b></summary>

- First public preview: Android 12L, taskbar and split-screen.
- Hardware H.264 playback, Linux 3.10.108, 384 MiB zRAM, experimental 1.536 GHz ceiling.

</details>

## Source code

### Final release

[**Source reconstruction bundle**](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip) · [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/lineage-19.1-final-20261218/SM-T560-T561-19.1-final-source-reconstruction.zip.sha256)

It contains pinned revisions, 27 patches, both device trees (including the out-of-manifest SM-T561 tree) and build documentation. Vendor inputs are sourced separately; proprietary files and private keys are excluded. The archive is verified, but a fresh build from it has not been performed. r1 reuses the original SM-T561 payloads.

<details>
<summary><b>Preview 2 source repositories and build instructions</b></summary>

- [Central manifest](https://github.com/Aleksa-1st/android_manifest_gtelwifi_preview2/tree/lineage-19.1-preview2)
- [GTELWIFI device tree](https://github.com/Aleksa-1st/android_device_samsung_gtelwifi/tree/lineage-19.1-preview2) (full upstream history)
- [Linux 3.10.108 kernel patches](https://github.com/Aleksa-1st/android_kernel_samsung_gtel3g-preview2-patches/tree/lineage-19.1-preview2)
- [SCX35 common tree patches](https://github.com/Aleksa-1st/android_device_samsung_scx35-common-preview2-patches/tree/lineage-19.1-preview2)
- [Vendor extraction](https://github.com/Aleksa-1st/android_vendor_samsung_gtelwifi-extraction/tree/lineage-19.1-preview2)

Use a fresh directory on a Linux filesystem. See the manifest README for host prerequisites, the pinned ARM GCC toolchain and vendor setup.

```sh
mkdir -p ~/gtelwifi-preview2
cd ~/gtelwifi-preview2
repo init -u https://github.com/Aleksa-1st/android_manifest_gtelwifi_preview2.git \
  -b refs/heads/lineage-19.1-preview2 -m default.xml \
  --partial-clone --no-clone-bundle --groups=default,-darwin
repo sync -c --no-tags --fail-fast -j4
python3 .repo/manifests/tools/apply-overlays.py "$PWD"
```

After setting up the toolchain and vendor files, build the Wi-Fi model:

```sh
source build/envsetup.sh
lunch lineage_gtelwifi-userdebug
m bacon
```

**Archives**

- [Preview 2 source bundle](../../releases/download/preview-2/gtelwifi-preview2-source.tar.gz) · [SHA-256](../../releases/download/preview-2/gtelwifi-preview2-source.tar.gz.sha256)
- [Complete kernel source and configuration](../../releases/download/preview-1/gtelwifi-preview1-kernel-source.tar.gz)

The bundle has 1,141 pinned upstream revisions, an inventory of 174 modified source paths, device and framework patches, the kernel configuration, vendor extraction instructions and packaging docs. Proprietary binaries and private keys are excluded. Patch application is verified; a fresh build and hardware test are not.

</details>

## Archived previews

- **Preview 2:** [ROM](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-2/lineage-19.1-20261211-UNOFFICIAL-gtelwifi-preview2.zip) · [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-2/lineage-19.1-20261211-UNOFFICIAL-gtelwifi-preview2.sha256) · [Release notes](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/preview-2)
- **Preview 1:** [ROM](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/lineage-19.1-20261201-UNOFFICIAL-gtelwifi-preview1.zip) · [Kernel source](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/gtelwifi-preview1-kernel-source.tar.gz) · [SHA-256](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/SM-T560-preview1-SHA256SUMS.txt) · [Test results](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/download/preview-1/SM-T560-preview1-test-results.txt) · [Release notes](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/releases/tag/preview-1)

## Reporting bugs

Use [GitHub Issues](https://github.com/Aleksa-1st/lineage-19.1-gtelwifi/issues) or [XDA](https://xdaforums.com/t/rom-12l-unofficial-final-lineageos-19-1-for-samsung-galaxy-tab-e-9-6-sm-t560-sm-t561-sm-t561y.4810888/) and include:

- Device model, bootloader and TWRP version
- ROM version, ZIP SHA-256 and installation method
- Installed GApps or modifications
- Description, steps to reproduce and logcat or recovery logs

Remove personal information and device identifiers from logs first.

## Credits

- [LineageOS](https://github.com/LineageOS): Android ROM project
- [Samsung/Spreadtrum kernel contributors](https://github.com/gtel3g/android_kernel_samsung_gtel3g): upstream kernel
- [A404](https://github.com/A404-0/kernel_source_samsung_gtel3g): kernel work and CPU frequency table
- [Pedro](https://github.com/pedrocarvs26-ops/android_kernel_samsung_sc7730se-4.9): experimental Linux 4.9 kernel
- notnoelchannel: hardware encoder restoration and compatibility suggestions
- alilo alilo: testing the earlier experimental SM-T561 build
- galaxyrushE: reporting the SM-T561Y installer issue and testing it
- All XDA members and testers

## Development and testing

I used OpenAI Codex and ChatGPT to help develop, troubleshoot and document this port, and Anthropic's Claude to help edit the documentation.

Development is in maintenance: reproducible bug reports and contributions are welcome, and no newer Android version is planned.

## Disclaimer

This is an unofficial project, not affiliated with Samsung or the official LineageOS project. Installing custom firmware may result in data loss or an unusable device. Keep a working backup.
