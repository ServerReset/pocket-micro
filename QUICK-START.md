# Pocket Micro - Quick Start

Everything is already set up. Turn it on and play.

## Everyday use

1. The device boots straight into **Daijishou**, the game launcher.
2. The platform strip is at the bottom of the Library page (d-pad left/right
   moves through the 40 platforms). Open a platform, pick a game, press **A**
   (or tap it).
3. The game starts directly in its emulator.
4. The **DOCS** platform opens this README (and any `.txt` in `/sdcard/Docs/`).

## Controls

| Button | What it does |
|---|---|
| D-pad / left stick | Navigate menus and in games |
| A / B / X / Y | Gamepad buttons (A = confirm, B = back in the launcher) |
| L1/R1 L2/R2 | Shoulder/trigger buttons (L2/R2 have analog) |
| Left/right stick click | L3 / R3 |
| SE | Select (also the RetroArch hotkey key) |
| ST | Start |
| Home | Home |
| RC | Recents |
| AYA | Notification shade |
| dots | Notification shade |
| Volume +/- | System volume |
| Power | Screen on/off |

In RetroArch: **SE+START** = menu, **SE+L3** = exit, **SE+R2** = save state,
**SE+L2** = load state, hold SE + R1 = fast forward.

## Getting ROMs onto the device

From the homelab hub (or any machine with adb):

```sh
/share/tools/pocket-push.sh nes ~/Downloads/game.nes   # -> /sdcard/ROMs/nes/
/share/tools/pocket-push.sh psp game.iso                # -> /sdcard/ROMs/psp/
```

Or manually: `adb connect 192.168.86.177:5555`, then
`adb push game.zip /sdcard/ROMs/<system>/`.

ROMs live in `/sdcard/ROMs/<system>/`. Daijishou syncs from those folders, so
new ROMs appear in the launcher after a refresh.

## If something does not respond

- No Home/Recents/shade from the extra buttons? They are mapped by keylayout
  (`/data/system/devices/keylayout/`); see [RESTORE.md](../RESTORE.md) for how
  the mapping is configured.
- RetroArch menu: SE+START.
- Sticks drift? Open the **Analog Calibrator** app (GammaAnalog).
- Performance modes: Quick Settings **Performance Mode** tile. (The GammaPad
  ABXY/mapping tiles are inactive because the daemon is stopped.)

## Handy ADB

```sh
adb connect 192.168.86.177:5555
adb shell                                 # device shell (root: su -c ...)
adb install -r app.apk                    # sideload apps
adb pull /sdcard/ROMs/nes/save.srm .       # copy a save out
```
