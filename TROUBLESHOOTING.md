# Troubleshooting — Pocket Micro / GammaOS Next

Every entry below comes from a real report in
[TheGammaSqueeze/GammaOSNext issues](https://github.com/TheGammaSqueeze/GammaOSNext/issues)
or from the release scripts. Error text is quoted exactly so you can match it.

## Quick index

| Symptom / error | Jump |
|---|---|
| `fastboot devices` shows nothing | [Device not detected](#device-not-detected) |
| No Volume-Up prompt after `fastboot flashing unlock` | [Unlock prompt never appears](#unlock-prompt-never-appears) |
| `FAILED (remote: 'Prohibit unlock operation')` | [Prohibit unlock](#prohibit-unlock-operation) |
| `Failed to find AVB_MAGIC at offset: 0` | [AVB_MAGIC](#failed-to-find-avb_magic-at-offset-0) |
| `Download is not allowed on locked devices` | [Locked device](#download-is-not-allowed-on-locked-devices) |
| `Failed to boot into userspace fastboot` at Step 5 | [Step 5](#step-5-failed-to-boot-into-userspace-fastboot) |
| `unknown command` / `partition does not exist` at Steps 6–8 | [Wrong mode](#unknown-command-or-partition-does-not-exist) |
| Boot loop / "No Valid OS found" | [Boot loop](#boot-loop-or-no-valid-os-found) |
| Stuck on GammaOS logo | [First boot](#stuck-on-the-gammaos-logo) |
| No MTP / USB file transfer | [USB](#usb-file-transfer-does-not-work) |
| No fingerprint | [Fingerprint](#fingerprint-is-missing) |
| Microphone does not work | [Mic](#microphone-does-not-work) |
| Power LED always on | [LED](#power-led-is-always-on) |
| Double button presses | [Double input](#double-button-presses) |
| Battery drains in sleep | [Sleep drain](#battery-drains-in-sleep) |
| Fan loud / always spinning | [Fan](#fan-is-loud-or-always-spinning) |
| 7-Zip asks for a password | [Extraction](#7-zip-asks-for-a-password) |
| Need to go back to stock | [Restore stock](GUIDE.md#113-restoring-stock) |

---

## Device not detected

**Symptoms:** `adb devices` empty, `fastboot devices` empty, `< waiting for any device >`.

Checklist, in order:

1. **Use a data cable.** Charge-only cables are the #1 cause. Try the cable that
   came with the device, or a known-good Samsung/Anker cable.
2. **Use a rear USB 2.0 port directly on the PC**, not a hub, dock or front-panel
   port.
3. **Install the drivers** on Windows (they are **not** in the GammaOS archive):
   ADB & Fastboot++ v1.1.1 from
   <https://github.com/K3V1991/ADB-and-FastbootPlusPlus/releases>, and a MediaTek
   USB VCOM driver (the stock package has one; the wiki references
   `Mediatek_Driver_Auto-Installer_5.1632.00.exe`).
4. **Accept the RSA prompt on the device.** On some units the "Allow USB
   debugging" dialog appears for only a second or two. Watch the screen while
   plugging in. Tick **Always allow**.
5. **Try with the screen off.** Multiple owners (upstream #191) could only see
   the device in adb once the Micro's screen timed out. Plug in, let the screen
   sleep, then run `adb devices`.
6. **Revoke and re-authorize:** Developer options → *Revoke USB debugging
   authorizations*, unplug, replug, accept.
7. **Restart the ADB server:** `adb kill-server && adb start-server`.
8. **Windows:** Device Manager → look for an unknown device or "Android" with a
   warning. Update driver → *Browse* → *Let me pick* → **Android ADB Interface**
   or **Android Bootloader Interface** → have disk → point at
   `%USERPROFILE%\AppData\Local\Android\Sdk\extras\google\usb_driver` (Google USB
   Driver). This is the fix that unblocked several fastbootd stalls.
9. **Linux:** install `android-tools-adb android-tools-fastboot`, add udev rules
   for MediaTek (`0e8d`) and Google (`18d1`), or run as root once to test.
10. **macOS:** `brew install --cask android-platform-tools`; allow any
    permission prompt.

If the device shows up in `lsusb` but not fastboot, it is a driver/interface
problem, not a cable problem.

---

## Unlock prompt never appears

**Symptoms:** after `fastboot flashing unlock`, the Micro stays on the AYANEO
logo and the PC says `< waiting for any device >`; power-cycling boots stock
fine. Reported in #37.

Fixes that worked:

- Replug the cable and run the command again; several owners needed 2–5 tries.
- Make sure **OEM unlocking** is enabled *and* the device has booted stock once
  after enabling it (some units only honour the unlock after a full boot).
- Use `adb reboot bootloader` rather than a key combo, and wait 10 s for the
  bootloader USB interface to enumerate before running fastboot.
- On Windows, install the Google USB driver manually (see above); the MediaTek
  preloader driver is not the bootloader driver.
- If it still fails, boot stock, do a factory reset from Settings, re-enable
  Developer options and try again.

The prompt itself is easy to miss: it appears on the Micro's screen and asks you
to press **Volume Up** within ~3 seconds.

---

## `Prohibit unlock operation`

**Symptoms:** repeated `FAILED (remote: 'Prohibit unlock operation')` in the log,
then the script continues and flashes anyway (upstream #54).

Meaning: the bootloader rejected the unlock because **OEM unlocking** was not
enabled in Developer options (or the toggle did not stick). `FlashPartitions.bat`
keeps retrying and proceeds as soon as `getvar unlocked` reports `yes`; if the
unlock did not really take, you end up flashing a locked device and get
"No Valid OS".

Fix:

1. Boot stock.
2. Settings → About → tap Build number 7×.
3. Developer options → enable **OEM unlocking** and **USB debugging**.
4. Reboot stock once, confirm the toggle is still on.
5. `adb reboot bootloader`, `fastboot flashing unlock`, press Volume Up.
6. Confirm with `fastboot getvar unlocked` → `unlocked: yes`.
7. Only then run `FlashPartitions.bat`.

---

## `Failed to find AVB_MAGIC at offset: 0`

**Symptoms:** Step 1 prints this, everything else says OKAY, then the device
boot-loops (upstream #38).

Cause: **fastboot 36.x** has a regression that mishandles the vbmeta image.
GammaOS ships and tests with **fastboot 35.0.1**.

Fix:

```sh
fastboot --version        # must be 35.0.1-...
```

Install ADB & Fastboot++ v1.1.1
([download](https://github.com/K3V1991/ADB-and-FastbootPlusPlus/releases); it is
not inside the GammaOS archive), remove the newer platform-tools from PATH, and
redo the flash. One owner confirmed that downgrading turned Step 1 into:

```
Rewriting vbmeta struct at offset: 0
Sending 'vbmeta_a' (8 KB)   OKAY
Writing 'vbmeta_a'          OKAY
```

Do **not** work around it with `fastboot flash vbmeta` (without the verity
flags): it writes, but Android Verified Boot stays enabled and the device still
boot-loops.

---

## `Download is not allowed on locked devices`

The device is not actually unlocked. Go back to
[Prohibit unlock](#prohibit-unlock-operation). `fastboot getvar unlocked` must
say `yes` before any `flash` command.

---

## Step 5 `Failed to boot into userspace fastboot`

**Symptoms:**

```
[Step 5] Rebooting into fastbootd...
< waiting for any device >
fastboot: error: Failed to boot into userspace fastboot; one or more components might be unbootable.
```

Followed by Steps 6–8 failing with `unknown command` / `partition does not
exist` (upstream #144).

This is almost always a **Windows driver** problem: the phone has rebooted into
fastbootd (you should see red **fastbootd** text on screen) but Windows has no
driver for that interface, so fastboot talks to the old bootloader interface or
nothing.

Fixes:

1. Look at the device: does it say **fastbootd** in red? If yes, the device is
   fine.
2. Device Manager → the Android device with a warning → *Update driver* →
   *Browse my computer* → *Let me pick* → **Android Bootloader Interface** (or
   **Android Composite ADB Interface**) → *Have Disk* → Google USB Driver
   (`android_winusb.inf`).
3. Do **not** choose "Bootloader" from the fastbootd on-screen menu. Leave it on
   the fastbootd screen; the PC drives it.
4. Run `fastboot devices` — it must list the device while fastbootd is showing.
5. Re-run `FlashPartitions.bat` from the start. Every step is repeatable.

On Linux, fastbootd needs no special driver, but the device re-enumerates with a
new USB product ID; if you use a udev rule, match the vendor ID (`0e8d`), not
the product ID.

---

## `unknown command` or `partition does not exist`

You are still in the **bootloader**, not **fastbootd**. Steps 6–8 only work in
userspace fastboot. Confirm the screen shows **fastbootd**; if not, run
`fastboot reboot fastboot` and wait. If that fails, see Step 5 above.

---

## Boot loop or "No Valid OS found"

Order of operations:

1. **Was the bootloader actually unlocked?** `fastboot getvar unlocked` → `yes`.
   If not, fix that first; flashing a locked device always boot-loops.
2. **Did Step 1 print `Failed to find AVB_MAGIC`?** Use fastboot 35.0.1 and
   reflash.
3. **Run `EraseUserData.bat`** (or `fastboot -w` + `fastboot erase userdata`).
   A stale stock userdata/metadata is a common cause of a loop after a correct
   flash.
4. **Reflash once more**, then erase data again.
5. If it still loops, restore stock with SP Flash Tool (see the guide), boot it
   once, then flash GammaOS again.

A single reboot during first boot is normal: the Full build needs one reboot to
finish setup.

---

## Stuck on the GammaOS logo

- First boot after a clean install can take **5–10 minutes**, especially on the
  Full build. Leave it plugged in.
- If it sits for 20+ minutes, force power-off (hold Power ~10 s), boot to
  fastboot: hold **Volume Up + Power** until the Android robot appears, then
  press **Power + Volume Up** again to open the recovery menu and choose **Enter
  fastboot**. Then run `EraseUserData.bat` from the PC and reboot.
- If it still hangs, reflash Steps 1–8. Do not interrupt Step 7 (system image,
  ~3 min).

---

## USB file transfer does not work

By design, the virtual gamepad owns the USB controller. Turn **off** the
**USB controller** (Joypad) Quick Settings tile, or:

```sh
adb shell setprop persist.gammaos.usbcontrollerswitch off
```

MTP should appear immediately. Turn it back on to use the built-in controls in
games. Upstream #110.

---

## Fingerprint is missing

Not a bug: GammaOS disables the fingerprint HAL to save battery and performance
(author's answer in #110). There is no supported way to re-enable it on v1.0.0.
If you need fingerprint, stay on stock.

---

## Microphone does not work

Open upstream bug #327. The reporter found the audio HAL and codec present but
no mic routes in the device tree; the author replied that GammaOS uses the stock
kernel and device tree, and the reporter confirmed stock also failed for them.
Treat the internal mic as non-functional on this build. A USB-C or Bluetooth
headset mic is the workaround; test it before relying on it for calls.

---

## Power LED is always on

Upstream #199. On stock the LED only lights while charging; GammaOS's
`init.gammaos_power.rc` explicitly writes `1` to

```
/sys/devices/platform/soc/11eb0000.i2c/i2c-2/2-0045/led_switch
```

every time the screen turns on. It is cosmetic. If you are rooted, you can test:

```sh
adb shell su -c 'echo 0 > /sys/devices/platform/soc/11eb0000.i2c/i2c-2/2-0045/led_switch'
```

It will come back on the next screen-on. A Magisk `service.sh` loop that writes
`0` every 20 s keeps it off at a small battery cost; see
`extras/led-off/README.md`. Do not expect AYANEO's LED settings app to work
here.

---

## Double button presses

Open upstream #349: "My Pocket Micro registers double inputs". Some owners
report GammaOS fixed it versus stock; others still see it. There is no debounce
setting in v1.0.0.

Diagnose with a gamepad tester app. If it only happens in one emulator, raise
that emulator's input deadzone/disable "analog to digital". If it happens in
every app, it is the `gammapad` layer or the hardware; reflashing does not
reliably fix it.

---

## Battery drains in sleep

GammaOS is aggressive about suspend (`enforcesleep` writes `mem` every 5 s when
the screen is off and unplugged), but Wi-Fi and a misbehaving app can still keep
the device awake.

1. Enable the **Deep sleep** Quick Settings tile.
2. Turn Wi-Fi and Bluetooth off before sleeping (or use airplane mode).
3. Check what woke it:

```sh
adb shell dumpsys deviceidle | head -60
adb shell dumpsys batterystats | grep -A30 "Device battery use since last full charge"
```

4. If you use a Bluetooth controller, note that `enforcesleep` can make
   reconnection slow; disable Deep sleep for that session.
5. A 1–2 %/hour standby drain is normal for this class of device.

---

## Fan is loud or always spinning

- Check `persist.gammaos.fan_mode`. `max` is 99 % duty and is loud; `cool` is
  40 %; `off` is 0.
- Auto mode spins up at 50 °C CPU / 45 °C GPU. On a warm day, or in Normal mode
  (GPU pinned at 1.1 GHz), auto will cycle often. Use Power Save for 2D systems.
- Do not block the rear vent. Do not play on fabric.
- Upstream reports of "fan control doesn't work" are from the **Classic** with
  AYANEO's own AYASettings app. GammaOS does not ship AYA's app; use the Fan
  Quick Settings tile instead.

---

## 7-Zip asks for a password

The release archive is encrypted. The password is published in the release
notes body on GitHub (Patreon exclusivity ended 13 Sep 2025). Do not download
"cracked" copies; verify the SHA-256 against
[firmware/NOTES.md](firmware/NOTES.md).

Extract with 7-Zip 23+ (or `7z x file.7z.001`). The `.001` is the only volume;
rename it to `.7z` if your tool insists.

---

## "Unsupported compression method" / broken archive

- Use 7-Zip, not the Windows built-in unzip.
- Download the full 1,891,589,163 bytes (Lite) — an interrupted download is the
  usual cause.
- Extract to a short ASCII path (`C:\micro`), not OneDrive/Desktop with spaces
  or a synced folder.

---

## After flashing: Play Store missing

You flashed **Lite**. Use Aurora Store (preinstalled) or reflash **Full**. You
cannot add GApps to Lite after the fact.

---

## Banking apps / Play Integrity fail

Expected: unlocked bootloader, `test-keys`, `userdebug` build, SELinux
permissive at boot. There is no clean fix; Play Integrity Fix-style Magisk
modules are a cat-and-mouse game and can break Play Services. Keep the Micro as
a game device; do banking on your phone.

---

## Netflix/Disney+ only play in SD

The vendor advertises **Widevine L3** (`ro.vendor.mtk_widevine_drm_l3_support=1`),
and the bootloader is unlocked. HD streaming is not available; SD is normal.

---

## Restore stock

See [GUIDE.md → Restoring stock](GUIDE.md#113-restoring-stock). Short version:
download the AYANEO *Pocket MICRO System Upgrade Package and Flashing Tool*
(20241120), run `SPFlashToolV6`, click **Choose** and select
`System Upgrade Package\download_agent\flash.xml`, set **Download** (leave
`userdata` checked for a clean restore), power the device fully off, click
Download and then connect USB. The Classic uses a different package (v20250924)
— do not cross-flash.
