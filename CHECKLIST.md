# Flash-day checklist — Pocket Micro → GammaOS Next v1.0.0

Print this or keep it open. Tick as you go. **Do not skip the backups or the
fastboot version check.**

> Prefer double-clicking? Use `SIMPLE-GUIDE.md` and `easy/START-HERE.bat`; this
> checklist is the manual version of the same flow.

## A. Before touching anything

- [ ] Device is a **Pocket Micro** or **Micro Classic** (not Pocket S/DMG/Air).
- [ ] Battery **> 50 %**; charger nearby.
- [ ] Photos, saves, ROMs, configs copied off (`adb pull /sdcard/…` or SD card).
- [ ] Google account **removed** (Settings → Accounts) to avoid FRP lock.
- [ ] Screen lock set to **None** / PIN removed.
- [ ] Stock firmware package downloaded for your exact model:
      Micro 20241120, Classic v20250924 (see [GUIDE.md](GUIDE.md#113-restoring-stock)).
- [ ] GammaOS **Lite** or **Full** archive downloaded, size matches, SHA-256
      checked (firmware/NOTES.md).
- [ ] Extracted to a short path (`C:\micro`), **not** OneDrive/Desktop.
- [ ] 7-Zip installed (23 or newer).
- [ ] `ADB-and-Fastboot++_v1.1.1.msi` installed (separate download) → **fastboot 35.0.1**.
- [ ] MediaTek driver installed (`Mediatek_Driver_Auto-Installer_5.1632.00.exe`).
- [ ] `fastboot --version` shows **35.0.1** (not 36.x).
- [ ] Good USB-C data cable, rear USB 2.0 port, no hub.

## B. Prepare the device

- [ ] Settings → About → tap **Build number** 7×.
- [ ] Developer options → **USB debugging** ON.
- [ ] Developer options → **OEM unlocking** ON.
- [ ] Reboot once into stock; confirm OEM unlocking is still ON.
- [ ] Set the controller layout to **Xbox** (some builds call it **English
      layout**) before flashing.
- [ ] Plug in; accept the RSA prompt (tick **Always allow**).
- [ ] `adb devices` lists the device.
      *If not:* let the screen turn off and retry; see TROUBLESHOOTING §Device not detected.

## C. Unlock

- [ ] `adb reboot bootloader`
- [ ] Wait 10 s; `fastboot devices` lists the device.
- [ ] `fastboot flashing unlock`
- [ ] On the device: press **Volume Up** within 3 s.
- [ ] `fastboot getvar unlocked` → **`unlocked: yes`**
- [ ] Device reboots with an **Orange State** warning (normal).
- [ ] Boot stock once and let it finish (recommended; fixes "No Valid OS" cases).

## D. Flash

- [ ] Close other adb/fastboot windows.
- [ ] Run `FlashPartitions.bat` from the extracted folder.
- [ ] Confirm `Y`.
- [ ] Step 1 prints `Rewriting vbmeta struct at offset: 0` — **not**
      `Failed to find AVB_MAGIC`.
- [ ] Steps 2–4 flash `boot_a`, `boot_b`, `vendor_boot_a` OKAY.
- [ ] Step 5 reboots to **fastbootd** (red text on screen). Do not pick
      "Bootloader" from its menu.
- [ ] Steps 6–8 complete; system takes ~3 min, vendor ~1 min.
- [ ] Script prints `Installation complete`.
- [ ] Run `EraseUserData.bat` (clean install only).
      *Upgrading GammaOS → GammaOS? Skip this.*
- [ ] Press **Power** once to reboot.

## E. First boot

- [ ] GammaOS logo appears (up to 5–10 min; Full needs a reboot after setup).
- [ ] Setup wizard: language, time zone, Wi-Fi.
- [ ] Analog stick calibration: centre, full circle, both sticks.
- [ ] Let "Installing applications/emulators" finish — do not power off.
- [ ] Reboot when prompted (Full build requires it).
- [ ] Daijisho home appears.

## F. Verify (5 minutes)

- [ ] `adb shell getprop ro.lineage.version` → `GammaOS_Next_v1`
- [ ] `adb shell getprop ro.build.version.security_patch` → `2024-06-05`
- [ ] `adb shell getprop ro.sf.lcd_density` → `200`
- [ ] `adb shell pm list packages | grep -E 'retroarch|daijishou|ppsspp|drast|flycast|mupen'`
- [ ] Magisk app opens, shows **27.0**, root granted.
- [ ] Wi-Fi + Bluetooth work.
- [ ] Speakers, USB-C audio/DAC, charging work.
- [ ] Buttons/sticks register in a gamepad tester (no double inputs).
- [ ] `/sdcard/ROMs` and `/sdcard/RetroArch` exist.
- [ ] Run `scripts/verify.sh` and keep the output.

## G. Tune (see GUIDE §Tuning)

- [ ] Fan tile → **auto** (or cool).
- [ ] Performance tile → Power Save for 2D, Normal for 3D.
- [ ] Deep sleep tile → ON.
- [ ] Display density comfortable (`wm density 240` if text is tiny).
- [ ] BIOS files in `/sdcard/RetroArch/system` (PS1/Saturn/DC/NDS as needed).
- [ ] ROMs in `/sdcard/ROMs/<system>`; scrape in Daijisho.
- [ ] Test one game per tier: GBA, SNES, PS1, PSP, N64, DC.
- [ ] `scripts/tune.sh --apply` (optional; reversible).
- [ ] Set up save backup (`scripts/backup-saves.sh` or Syncthing).

## Abort conditions

Stop and re-read the troubleshooting file if:

- `fastboot devices` is empty **after** driver install and cable swaps.
- `getvar unlocked` is not `yes`.
- Step 1 shows `Failed to find AVB_MAGIC`.
- Step 5 does not reach fastbootd.
- The device is not a Pocket Micro/Classic.

Nothing in this process is one-way: the stock package restores the device.
