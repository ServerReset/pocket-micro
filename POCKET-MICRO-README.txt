POCKET MICRO - SETUP NOTES
=====================
Device: AYANEO Pocket Micro / GammaOS Next (Android 13 GSI) / Magisk root
Date:   2026-12-09

WHERE TO PUT ROMs
-----------------
Put game files in /sdcard/ROMs/<system>/ using these folder names:

  nes          Nintendo Entertainment System      snes         Super Nintendo
  gb           Game Boy                          gbc          Game Boy Color
  gba          Game Boy Advance                 n64          Nintendo 64
  nds          Nintendo DS                      psp          PlayStation Portable
  psx          PlayStation                       dreamcast    Sega Dreamcast
  gc           GameCube                          wii          Wii
  genesis      Sega Genesis/Mega Drive           mastersystem Sega Master System
  gamegear     Sega Game Gear                    ngpc         NeoGeo Pocket Color
  pico8        PICO-8

Also ready (added 2026-12-09, drop ROMs in the matching /sdcard/ROMs folder):
  3do amstradcpc arcade atari2600 atari5200 atari7800 atarilynx colecovision
  c64 amiga intellivision msx videopac (Odyssey 2) virtualboy pcengine
  pcenginecd vectrex wonderswan zxspectrum zx81

From a computer with adb:
  adb connect 192.168.86.177:5555
  adb push game.zip /sdcard/ROMs/nes/

Or from the homelab hub: /share/tools/pocket-push.sh nes game.zip

After adding ROMs, open Daijishou and refresh/sync the platform
(Library page -> Refresh ROMs) so the game shows up.

HOW GAMES START
---------------
Power on -> Daijishou launcher -> platform -> game -> A (or tap).
The game boots directly in its emulator (RetroArch for most systems,
DraStic for DS, PPSSPP for PSP, Flycast for Dreamcast, Dolphin for GC/Wii,
AetherSX2 for PS2, Azahar for 3DS).

CONTROLS
--------
A/B/X/Y, L1/R1, L2/R2 (analog triggers), L3/R3 stick clicks, D-pad and both
sticks are standard gamepad inputs. SE = Select, ST = Start.

Extra buttons (GammaPad daemon is disabled so Android sees them directly,
see /data/adb/service.d/10-stop-gammapad.sh):
  Home button -> HOME
  RC button   -> RECENTS
  AYA button  -> notification shade
  dots button -> notification shade

Keylayouts:
  /data/system/devices/keylayout/Vendor_0001_Product_0001.kl
      This device id is shared by gpio_keys and mtk-pmic-keys (power,
      volume up), so the file is a full copy of Generic.kl with these
      lines changed/added: key 753 HOME / key 754 NOTIFICATION /
      key 760 APP_SWITCH. Never reduce it to just those three lines or
      the power button and Volume Up stop working.
  /data/system/devices/keylayout/Vendor_4001_Product_0428.kl  (AYANEO pad)
      copy of Generic.kl with: key 316 NOTIFICATION  (dots = BTN_MODE)

To restore GammaOS's own button handling: delete both keylayout files and
10-stop-gammapad.sh, then reboot (the ABXY swap / Edit Mappings tiles come
back, but Home/RC/AYA/dots stop working).

RESTORING TO STANDARD SOFTWARE
------------------------------
1) Buttons only:
   adb shell su -c 'rm -f /data/system/devices/keylayout/Vendor_0001_Product_0001.kl \
     /data/system/devices/keylayout/Vendor_4001_Product_0428.kl \
     /data/adb/service.d/10-stop-gammapad.sh' && adb reboot
2) Launcher/emulator configs: restore the Daijishou DB from
   /sdcard/dj-backup-20261208.db (see the RESTORE.md in the GitHub repo).
3) Clean GammaOS reinstall: re-flash the GammaOS image with fastboot.
4) Factory AYANEO software: SP Flash Tool with the AYANEO package
   (GUIDE.md section 11.3 / firmware/stock-flashing-tutorial.txt).
Full details: https://github.com/ServerReset/pocket-micro -> RESTORE.md

RETROARCH HOTKEYS
-----------------
  SE + START   open/close menu
  SE + L3      exit RetroArch
  SE + R2      save state       SE + L2   load state
  SE + R1      fast forward     SE + Y    screenshot

USEFUL QUICK SETTINGS TILES
--------------------------
Performance Mode (Max / Normal / Power Save), Fan, Deep Sleep,
USB Controller switch (off = MTP over USB), ABXY swap, Edit Mappings.

ADB
---
adb connect 192.168.86.177:5555    (always on, no cable needed)
adb shell                         (root: su -c ...)

TROUBLESHOOTING
---------------
- Sticks drift?      Analog Calibrator app (GammaAnalog)
- Game won't start?  Check the ROM extension matches the system.
- Emulator menu?     RetroArch: SE+START.
- Stuck button map?  /data/GammaPad/MAPPINGS (stock backup: MAPPINGS.stock)

This file is also readable from the launcher: Daijishou -> DOCS platform
(any .txt in /sdcard/Docs appears there).

Full docs: /share/projects/pocket-micro on the homelab hub.
Online: https://github.com/ServerReset/pocket-micro
