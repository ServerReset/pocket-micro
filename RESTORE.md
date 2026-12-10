# Restoring the Pocket Micro

Everything here is reversible. Pick the level you need - each level undoes more
than the one before.

## Level 1 - undo the button customization only

Back to GammaOS's own button handling (`gammapad`), which keeps the GammaPad
quick-settings tiles working but makes the extra buttons limited again
(Back / Menu / All apps).

```sh
adb connect 192.168.86.177:5555
adb shell su -c 'rm -f /data/system/devices/keylayout/Vendor_0001_Product_0001.kl \
                       /data/system/devices/keylayout/Vendor_4001_Product_0428.kl \
                       /data/adb/service.d/10-stop-gammapad.sh'
adb reboot
```

After reboot `gammapad` runs again. The `MAPPINGS` file was never changed from
stock; a stock copy is at `/data/GammaPad/MAPPINGS.stock`.

## Level 2 - undo Daijishou / RetroArch / Android tweaks

| What | Restore from |
|---|---|
| Daijishou database | `/sdcard/dj-backup-20261208.db` or `backups/20261126/daijishou.db` in this repo |
| RetroArch config | `backups/20261126/retroarch-config/retroarch.cfg` |
| Dolphin / DuckStation / PPSSPP configs | `backups/20261126/` |
| Animation scales | `adb shell settings put global window_animation_scale 1.0` (same for `transition_animation_scale`, `animator_duration_scale`) |

Restoring the Daijishou database (app must be stopped):

```sh
adb shell am force-stop com.magneticchen.daijishou
adb push daijishou.db /sdcard/dj-restore.db
adb shell su -c 'cat /sdcard/dj-restore.db > /data/data/com.magneticchen.daijishou/databases/Daijishou.db \
                 && chown u0_a158:u0_a158 /data/data/com.magneticchen.daijishou/databases/Daijishou.db \
                 && chmod 660 /data/data/com.magneticchen.daijishou/databases/Daijishou.db \
                 && rm /sdcard/dj-restore.db'
```

## Level 3 - clean GammaOS reinstall

Re-flash GammaOS Next with the same image that is on the device now (see
[GUIDE.md](GUIDE.md), section 5, or the Windows bundle in `easy/`). Bootloader
unlocking is already done, so it is just fastboot flashing plus an
`EraseUserData` step. Take a backup first:

```sh
adb pull /sdcard/ROMs ./ROMs-backup
adb pull /sdcard/RetroArch ./RetroArch-backup
adb pull /sdcard/Android/data/com.github.stenzek.duckstation ./duckstation-backup
```

## Level 4 - back to AYANEO stock firmware

This wipes everything and returns the device to factory AYANEO software
(Android with AYA Space). You need a Windows PC, the AYANEO "System Upgrade
Package and Flashing Tool" ZIP and a USB-C data cable.

1. Extract the AYANEO package to a short path (e.g. `C:\micro-stock`).
2. Install the MediaTek USB driver from the package.
3. Run `Flashing Tool\SP_Flash_Tool_v6\SPFlashToolV6.exe` as administrator.
4. Click **Choose** and select `System Upgrade Package\download_agent\flash.xml`.
5. Set the action to **Download**. Leave `userdata` checked for a clean wipe
   (uncheck only to keep data).
6. Power the Micro completely off.
7. Click **Download first**, then connect USB-C. If the tool does not see it,
   unplug, hold **Volume Up + Volume Down**, and reconnect while holding.
8. Wait for the green check, then the device boots to stock.

The original AYANEO tutorial text is in
[firmware/stock-flashing-tutorial.txt](firmware/stock-flashing-tutorial.txt) and
the full step-by-step is in [GUIDE.md](GUIDE.md) section 11.3.

## What survives what

| Operation | ROMs / saves on /sdcard | Apps and settings |
|---|---|---|
| Level 1 (config files) | survive | survive |
| Level 2 (DB / configs) | survive | library and emulator settings replaced |
| Level 3 (GammaOS reflash with EraseUserData) | **wiped** unless backed up | wiped |
| Level 4 (stock firmware) | **wiped** | wiped |
