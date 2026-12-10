# Sources and verification log

Compiled 2026-11-25. Primary sources are preferred; review-site claims are used
only for hardware/battery context and are marked as such.

## Upstream project

1. **GammaOS Next releases** — `v.1.0.0-AYANEOPOCKETMICRO`, published
   2025-07-15. Release notes state Android 13 / LineageOS 20, Full/Lite, Daijisho
   + RetroArch, button remapping, stick calibration, Deep Sleep, performance
   governors, Quick Settings tiles, L2/R2 fixes, relaxed scoped storage, Magisk.
   Also lists known issues: Deep Sleep resume, reboot needed after Full install.
   <https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-AYANEOPOCKETMICRO>
2. **Installation wiki (device section)** — prerequisites, unlock, flash,
   erase, troubleshooting, stock-firmware link.
   <https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-Next-Installation#ayaneo-pocket-micro>
3. **Wiki home / OTA page** — OTA only for v1.3.x+, so the Micro (v1.0.0) has no
   OTA path. <https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-OTA-Updates>
4. **Changelog** — v1.0.0 feature list and later platform changes (used to
   distinguish what is *not* in the Micro build, e.g. GammaShader/BFI/Toolbox).
   <https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-Next-Changelog>
5. **Hotkeys** — Home/Back is the RetroArch hotkey; L3+R3 or short Home opens the
   menu; Hotkey+L2 load state, +R2 save state, +R1 fast-forward, +X FPS, +Y
   screenshot; long-press Home saves and quits.
   <https://github.com/TheGammaSqueeze/GammaOSNext/wiki/Hotkey-Information-for-GammaOS>
6. **README supported-devices table** — Pocket Micro is at v1, Pocket-S/AIR are
   "planned".
   <https://github.com/TheGammaSqueeze/GammaOSNext/blob/main/README.md>

## GitHub issues used as evidence

| Issue | What it establishes |
|---|---|
| [#191](https://github.com/TheGammaSqueeze/GammaOSNext/issues/191) | Wiki step corrected to `adb reboot bootloader` → `fastboot flashing unlock`; screen-off ADB quirk; Google USB driver fix; Xbox layout tip; author confirms the G99 bootloader unlocks and the install is supported on Micro and Classic. |
| [#37](https://github.com/TheGammaSqueeze/GammaOSNext/issues/37) | Unlock prompt sometimes does not appear; retry/replug fixes it. |
| [#38](https://github.com/TheGammaSqueeze/GammaOSNext/issues/38) | `Failed to find AVB_MAGIC at offset: 0`; fastboot 36.0.1 vs 35.0.1; vbmeta/vendor_boot/boot manual command list. |
| [#54](https://github.com/TheGammaSqueeze/GammaOSNext/issues/54) | `Prohibit unlock operation` repeated when OEM unlocking is off; cable advice. |
| [#144](https://github.com/TheGammaSqueeze/GammaOSNext/issues/144) | Full script log; Step 5 fastbootd failure due to driver; do not choose "Bootloader" from fastbootd; Unisoc/Google driver links. |
| [#110](https://github.com/TheGammaSqueeze/GammaOSNext/issues/110) | USB transfer requires disabling the Joypad; fingerprint deliberately disabled to save battery/performance. |
| [#199](https://github.com/TheGammaSqueeze/GammaOSNext/issues/199) | Power LED always on in GammaOS vs charging-only on stock. |
| [#327](https://github.com/TheGammaSqueeze/GammaOSNext/issues/327) | Internal mic not detected; author says same kernel/DT as stock; reporter says stock also failed. |
| [#349](https://github.com/TheGammaSqueeze/GammaOSNext/issues/349) | Double inputs on Pocket Micro; open feature request for debounce. |

## Hardware and reviews

7. **HandheldWiki — AYANEO Pocket Micro / Antech Core Micro** — Helio G99, 6/8 GB
   LPDDR4X, 128/256 GB UFS 2.2, 3.5" 960×640 IPS 60 Hz, 2600 mAh, Wi-Fi 5, BT
   5.2, 233 g, microSD, no video out, USB-C audio only, fan.
   <https://handheldwiki.com/ayaneo-pocket-micro-antech-core-micro>
8. **Retro Handhelds review** — specs, 3:2 panel, GBA 4× scaling, controls.
   <https://retrohandhelds.gg/ayaneo-pocket-micro-review>
9. **Android Central review** — display/CPU/storage table, USB 2.0, microSD.
   <https://androidcentral.com/gaming/ayaneo-pocket-micro-review>
10. **DROIX review** — ~3 h heavy use, up to ~6 h average, fan noise/temperature.
    <https://droix.net/blogs/ayaneo-pocket-micro-review>
11. **Retro Dodo review** — 4–6 h gameplay.
    <https://retrododo.com/ayaneo-pocket-micro-review/>
12. **Time Extension review** — fan becomes noisy under sustained load.
    <https://timeextension.com/reviews/ayaneo-pocket-micro-a-truly-portable-android-emulation-handheld>
13. **Pocket Micro Classic** — no analog sticks, no 3.5 mm jack, Helio G99,
    960×640, $179+.
    <https://liliputing.com/ayaneo-pocket-micro-classic-is-a-tiny-android-handheld-without-analog-sticks-for-179-and-up/>
    <https://pocket-gaming.org/device/ayaneo-ayaneo-pocket-micro-classic>
14. **AYANEO Pocket Micro Classic stock package** — v20250924, different from
    the original Micro's 20241120 package.
    <https://wiki.droix.store/sources/ayaneo-pocket-micro-classic-supplier-resources>

## Stock firmware

15. **AYANEO Pocket MICRO System Upgrade Package and Flashing Tool_20241120.zip**
    (Google Drive, 1,809,809,094 bytes; SHA-256
    `3fc9f9e7…4709ad7`) — linked from the GammaOS wiki as the optional stock
    restore. Downloaded and hashed on 2026-11-25; contains SP Flash Tool V6, the
    `MT6789_Android_scatter.xml`, `download_agent/flash.xml`, the full
    `super.img`, and `Flashing Tutorial.docx`. The tutorial's steps are quoted in
    [firmware/NOTES.md](firmware/NOTES.md#1a-stock-recovery-package-verified).
    <https://drive.google.com/file/d/1KPpVTWkue0KbxrzvCuRpUPOFeTn5LWHI/view>
16. **Pocket Micro update procedure** — extract, `Flashing Tool` →
    `SP_Flash_Tool_V6` → `SPFlashToolV6.exe`; the tool has a **Download-XML**
    drop-down with a folder icon, and the device must be fully powered off before
    connecting USB.
    <https://www.reddit.com/r/ayaneo/comments/1ibitzm/pocket_micro_update_issues/>
17. **SP Flash Tool v6 stock-restore walkthrough** (KT-R1 section of the same
    GammaOS wiki; identical tool): Download-XML → `download_agent/flash.xml`,
    Download, Auto Reboot, plug in while off.
    <https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-Next-Installation>
18. **DROIX firmware archive** — confirms the 20241120 package is 1.7 GB and
    still hosted. <https://droix.net/knowledge-base/device/ayaneo-pocket-micro>

## Local verification (what was actually checked)

Performed on the homelab Proxmox VM on 2026-11-25:

```
$ sha256sum AYANEO_Pocket_Micro_GammaOSNext_Lite_v1.7z.001
98e0a0feea9f94c1260b10bc74b91a0f84b6f079b35b69ca1e871363b5afceb0

$ 7z l …
Type = Split   Physical Size = 1891589163   Volumes = 1
Method = LZMA2:30 7zAES   Solid = +   Blocks = 1
7 files, 2 folders, uncompressed 4,319,496,148 bytes

$ file flash/*
boot_custom.img:   Android bootimg
system_custom.img: Linux rev 1.0 ext2 filesystem (ext4)
vendor_custom.img: Linux rev 1.0 ext2 filesystem, label "vendor"
vbmeta_custom.img: data (8,192 bytes)

$ grep … /system/build.prop
ro.lineage.version=GammaOS_Next_v1
ro.build.version.release=13
ro.build.version.security_patch=2024-06-05
ro.build.type=userdebug
ro.build.tags=test-keys

$ grep … /vendor/build.prop
ro.product.vendor.device=Pocket_Micro
ro.board.platform=mt6789
ro.sf.lcd_density=200
ro.config.low_ram=true
ro.vendor.mtk_widevine_drm_l3_support=1
service.adb.tcp.port=5555

$ strings /vendor/lib64/egl/mt6789/libGLES_mali.so | grep Valhall
1.4 Valhall-"r32p1-01eac0"

$ cat /vendor/bin/setclock_powersave.sh   # 390 MHz GPU, 1.0 GHz A55, 725 MHz A76
$ cat /vendor/bin/setfan_off.sh            # yt_fan_start = 0
$ cat /vendor/etc/init/init.gammaos_fan.rc # fan_mode ∈ off/cool/max/auto
$ cat /vendor/etc/init/init.gammaos_power.rc # performance_mode ∈ max/stock/powersave
$ cat /system/bin/setup.sh                 # first-boot app installs
$ unzip -p LineageSetupWizard.apk classes.dex | strings | grep setup.sh
/system/bin/setup.sh
```

Additional checks:

- GitHub API confirmed asset names, byte sizes and download counts.
- Archive listings for both Lite and Full show **7 files, 2 folders** and no
  `MTK_USB_DRIVER`/`tools` directory. The wiki's "in the release archive" wording
  for ADB/driver installers is generic and does not match this release; the guide
  tells you to download those separately.
- `experimental-ktr1-malidriver-r38p1.zip` downloaded and inspected:
  `module.prop` (`Gamma_ktr1driver`, 2023-07-04) and r38p1 `libGLES_mali.so` for
  `mt6789`; SHA-256 `b34e3225…a88458`.
- Full build: size 2,080,491,339, SHA-256
  `4a5bcb7e…e42234b`; same scripts, system image 3,807,268,864 bytes.
- Stock package: 1,809,809,094 bytes, SHA-256
  `3fc9f9e7…4709ad7`; contains SP Flash Tool V6, `flash.xml`, `flash.xsd`,
  `MT6789_Android_scatter.xml`, `super.img` and `Flashing Tutorial.docx`.

### Easy bundle (Windows) checks

Run on FLUFFY (Windows 11, PowerShell 5.1.26100) on 2026-11-25:

- All eight `.ps1` files parse with `[scriptblock]::Create(...)`.
- `platform-tools_r35.0.1-win.zip` downloads and extracts; `fastboot --version` is
  **35.0.1-11580240**.
- `7zr.exe` extracts an AES-encrypted 7z (the same method used for the Full
  archive) and verifies content.
- Google Drive resolution returns a direct URL; `HEAD` reports
  **200 / 1,809,809,094 bytes**. GitHub Full asset `HEAD` reports
  **200 / 2,080,491,339 bytes**.
- `prepare.ps1 -CheckOnly`, `flash.ps1 -DryRun`, `restore-stock.ps1 -Auto -DryRun`
  print the expected paths/commands without touching a device.
- SP Flash Tool V6 console mode was run against the real `flash.xml` with no
  device: it parsed the command line, validated the XML schema, verified image
  checksums, and scanned USB for 120 s before timing out (log in
  [evidence/spflashtool-console.txt](evidence/spflashtool-console.txt)).

The bundle was **not** run end-to-end on a physical Micro (no unit was available).
The individual pieces above were tested, and the flashing commands are the
release's own `.bat` sequence.

## Confidence notes

- **Not done:** no physical Pocket Micro was flashed while writing this guide. The
  flash procedure is the release's own `FlashPartitions.bat` command sequence;
  success/error signatures come from owner logs in the issues. Treat the first
  flash as you would any bootloader unlock: back up, keep the stock package, and
  don't rush.
- **High confidence:** flash procedure, script steps, partition layout, build
  props, preinstalled apps, performance/fan behaviour, known issues — all read
  from the image or author statements.
- **Medium confidence:** "expected performance" per system; these are Helio G99
  class expectations plus the shipped emulator defaults, not a per-game benchmark
  run on this exact unit. Measure before trusting.
- **Low confidence / avoid:** claims that a newer GammaOS build works on the
  Micro (none exists), that fingerprint/mic can be re-enabled, that USB-C video
  out exists, or that the r38p1 driver is a guaranteed speed-up.
