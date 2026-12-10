# AYANEO Pocket Micro — GammaOS Next field guide

A complete, verified guide to unlocking, flashing and tuning the AYANEO Pocket Micro
(and Pocket Micro Classic) with **GammaOS Next v1.0.0**.

Written 2026-11-25 against the actual release image
(`AYANEO_Pocket_Micro_GammaOSNext_Lite_v1.7z.001`, SHA-256
`98e0a0fe…5afceb0`), the upstream wiki, and the project's GitHub issues.
Firmware claims were checked against files extracted from that image; hardware
and battery context comes from the reviews listed in
[SOURCES.md](SOURCES.md). No physical unit was flashed for this guide — the flash
steps are the release's own script, and the error/success signatures are from
owner logs.

## Read in this order

| File | What it is |
|---|---|
| **[SIMPLE-GUIDE.md](SIMPLE-GUIDE.md)** | **Start here if you want the easy path.** Full build, four steps, built-in stock recovery. |
| **[easy/](easy/README.txt)** | Double-click Windows bundle: prepare, flash, tune, check, backup, recover, restore stock. |
| **[GUIDE.md](GUIDE.md)** | The full reference. Unlock → flash → first boot → tuning → emulators → recovery. |
| [CHECKLIST.md](CHECKLIST.md) | One-page, printable checklist for flash day. |
| [TUNING.md](TUNING.md) | Reference tables: performance/fan modes, exact frequencies, per-system emulator settings, GammaOS properties. |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Every known failure mode, its exact error text, and the fix. |
| [firmware/NOTES.md](firmware/NOTES.md) | What is actually inside the GammaOS image (apps, props, init scripts, checksums). Evidence for the claims in the guide. |
| [SOURCES.md](SOURCES.md) | Links, quotes and verification log. |

## Scripts

```sh
scripts/verify.sh          # audit a running device over adb (no changes)
scripts/tune.sh            # conservative post-flash tuning (reversible)
scripts/backup-saves.sh    # pull saves/states/config to this machine
scripts/flash-linux.sh     # unofficial Linux/macOS flasher; dry-run by default
```

All scripts are `bash`, take `--help`, and do nothing destructive without an
explicit flag.

## The 60-second version

1. **Back up, remove your Google account and screen lock, charge above 50 %.**
2. On the Micro: Settings → About → tap Build number 7×, then enable
   **USB debugging** and **OEM unlocking**.
3. On a Windows PC: install ADB & Fastboot++ v1.1.1 (separate download, not in
   the GammaOS archive) and a MediaTek USB driver. Use **fastboot 35.0.1**, not
   36.x.
4. `adb reboot bootloader` → `fastboot flashing unlock` → press **Volume Up**
   on the device. It wipes and reboots with an "Orange State" warning.
5. Extract the GammaOS archive to a short path (e.g. `C:\micro`), run
   `FlashPartitions.bat`, wait ~10 min, then `EraseUserData.bat`, then tap
   Power.
6. First boot: calibrate sticks, let it install the emulator stack, reboot when
   asked.
7. Tune: `scripts/tune.sh --apply`, set fan to **auto**, pick **Normal** for 3D
   and **Power Save** for 8/16-bit, add your BIOS files, drop ROMs in
   `/sdcard/ROMs/<system>`.

If something goes wrong, go straight to [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
The device is almost always recoverable with the stock SP Flash Tool package.
