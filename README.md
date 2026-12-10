# AYANEO Pocket Micro - homelab setup

This repo documents a **live** Pocket Micro running **GammaOS Next**
(Android 13 GSI, TrebleDroid + GApps, Magisk root), fully set up for
pick-up-and-play emulation, and how to put it back to anything standard.

| Launcher | Docs platform | Gameplay |
|---|---|---|
| ![launcher](screenshots/launcher.png) | ![docs](screenshots/docs-platform.png) | ![game](screenshots/gameplay-gba.png) |

## The device as it is now

- **Launcher:** Daijishou - boots straight into the game library.
  **40 platforms** configured (20 shipped + 20 added), every one with an
  installed default emulator. ROMs live in `/sdcard/ROMs/<system>/`.
- **Emulators:** RetroArch 64 (huge core set), DraStic (NDS), PPSSPP (PSP),
  Dolphin (GC/Wii), Flycast (Dreamcast), AetherSX2 (PS2), Azahar (3DS),
  DuckStation (PSX), Mupen64Plus AE.
- **Verified:** all 36 ROM files in the library booted; ~60 FPS measured on
  NES/SNES/GBA/PSX/N64; end-to-end launches through Daijishou for NES, NDS,
  PSP and Dreamcast.
- **Buttons:**
  | Button | Action |
  |---|---|
  | Home | Home |
  | RC | Recents |
  | AYA | Notification shade |
  | dots | Notification shade |
  | ABXY, L/R, L2/R2, L3/R3, d-pad, sticks, SE, ST | Standard gamepad |

  Implemented by letting Android own the buttons directly (GammaPad's daemon
  is disabled); see [device-config/](device-config/).
- **Docs on the device:** the launcher has a **Docs** platform that opens
  `/sdcard/POCKET-MICRO-README.txt` (and any other `.txt` in `/sdcard/Docs/`).
- **ROM transfer:** `/share/tools/pocket-push.sh <system> <file>` on the homelab
  hub, or `adb push` to `/sdcard/ROMs/<system>/` over the always-on adb at
  TCP 5555.

## Documentation index

| File | What it is |
|---|---|
| **[QUICK-START.md](QUICK-START.md)** | How to use the device day to day (controls, hotkeys, ROMs, ADB). |
| **[POCKET-MICRO-README.txt](POCKET-MICRO-README.txt)** | Same quick reference, copied onto the device at `/sdcard/` and readable from the Docs platform. |
| **[SESSION-2026-12-08.md](SESSION-2026-12-08.md)** | Complete log of what was tested, found and changed, with evidence. |
| **[RESTORE.md](RESTORE.md)** | How to go back: buttons, configs, clean GammaOS reinstall, AYANEO stock firmware. |
| **[SETUP-NOTES.txt](SETUP-NOTES.txt)** | Inventory of the installed emulators, BIOS files, launcher defaults and backups. |
| [device-config/](device-config/) | The live keylayouts and boot script that make the extra buttons work. |
| [screenshots/](screenshots/) | Screenshots of the running device. |

## History - how the device was built

Field-guide documents written for flashing GammaOS Next onto the device
(kept for reference):

| File | What it is |
|---|---|
| [GUIDE.md](GUIDE.md) | Full reference: unlock, flash, first boot, tuning, emulators, recovery, restoring stock. |
| [SIMPLE-GUIDE.md](SIMPLE-GUIDE.md) | Short version of the flashing process. |
| [TUNING.md](TUNING.md) | Performance/fan modes, exact frequencies, per-system emulator settings. |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Known failure modes with exact error text and fixes. |
| [CHECKLIST.md](CHECKLIST.md) | Printable flash-day checklist. |
| [SOURCES.md](SOURCES.md) | Links, quotes and verification log. |

## Handy ADB

```sh
adb connect 192.168.86.177:5555
adb shell                     # root available via: su -c '<cmd>'
adb install -r app.apk
adb pull /sdcard/ROMs/nes/game.srm .
```
