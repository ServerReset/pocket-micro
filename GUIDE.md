# AYANEO Pocket Micro — the complete GammaOS Next guide

**Unlock → flash → tune → play.** Written for the original Pocket Micro and the
Pocket Micro Classic, on GammaOS Next **v1.0.0** (the only release for this
device as of November 2026).

> **Just want it done?** Use **[SIMPLE-GUIDE.md](SIMPLE-GUIDE.md)** and the
> double-click Windows bundle in **[easy/](easy/README.txt)**. It automates
> prepare, unlock, flash, wipe, tune and stock restore.

This is not a reprint of the wiki. It was written against the actual release
image: the scripts, build properties, init services, preinstalled apps and
emulator configs were extracted and read. Where something is uncertain, it says
so. Where a claim comes from a review rather than the firmware, it is marked.

> **Risk in one sentence:** unlocking wipes the device, voids the warranty and
> breaks Play Integrity/DRM; the flash itself is reversible with AYANEO's stock
> package, and there is no known hard-brick path with the files linked here.
> Read §3 before you plug anything in.

---

## Contents

1. [The device, and what GammaOS changes](#1-the-device-and-what-gammaos-changes)
2. [Choose your build](#2-choose-your-build)
3. [Before you start](#3-before-you-start)
4. [Unlock the bootloader](#4-unlock-the-bootloader)
5. [Flash GammaOS Next](#5-flash-gammaos-next)
6. [First boot and verification](#6-first-boot-and-verification)
7. [Tuning](#7-tuning)
8. [The emulator stack](#8-the-emulator-stack)
9. [Advanced: root, drivers and automation](#9-advanced-root-drivers-and-automation)
10. [Known issues](#10-known-issues)
11. [Maintenance, updates and restoring stock](#11-maintenance-updates-and-restoring-stock)
12. [FAQ](#12-faq)
13. [Appendix: command reference](#13-appendix-command-reference)

---

## 1. The device, and what GammaOS changes

### The hardware

| | Pocket Micro (2024) | Pocket Micro Classic (2025) |
|---|---|---|
| SoC | MediaTek Helio G99 (2× A76 2.2 GHz + 6× A55 2.0 GHz) | same |
| GPU | Mali-G57 MC2, up to 1.1 GHz | same |
| RAM / storage | 6 or 8 GB LPDDR4X / 128 or 256 GB UFS 2.2 | 6 or 8 GB / 128 or 256 GB |
| Screen | 3.5" IPS, 960 × 640, 60 Hz, touch, 329 ppi | same |
| Battery | 2600 mAh | 2600 mAh |
| Cooling | active fan | active fan |
| Controls | D-pad, ABXY, **two hall-effect sticks**, L1/L2/R1/R2, Start/Select, Home, AYA, two extra buttons, gyro, linear motor, fingerprint power button | same minus the sticks |
| Audio | dual stereo speakers, **no 3.5 mm jack**, USB-C audio | same |
| Ports | USB-C **2.0** (data/audio, **no video out**), microSD | same |
| Wireless | Wi-Fi 5, Bluetooth 5.2 | same |
| Size / weight | 156 × 63 × 18 mm, 233 g | similar |
| Stock OS | Android 13 + AYA Space | Android 13 + AYA Space |

Two consequences people miss:

- **No video output.** USB-C is USB 2.0 with no DisplayPort alt mode. A dock will
  charge and carry data, not drive a TV. Streaming to the device is fine;
  outputting from it is not possible.
- **No headphone jack.** Use a USB-C DAC (any UAC-compatible dongle) or Bluetooth.
  The vendor Bluetooth stack advertises SBC/AAC, not aptX/LDAC.

The same hardware was sold in some markets as the **Antech Core Micro**; the
GammaOS image and the procedure here apply. Do not confuse it with the Pocket
DMG (Snapdragon), Pocket S, Pocket Air or Pocket Air Mini — those are different
SoCs and different images.

The panel is exactly 4× a Game Boy Advance (240 × 160 → 960 × 640) and exactly
2× the PSP's resolution (480 × 272 → 960 × 544, leaving small bars). That is the
device's party trick, and the emulator setup in §8 is built around it.

### What GammaOS Next actually is

A **LineageOS 20 / Android 13 GSI** (`lineage_arm64_bvN`) with AYANEO's MT6789
vendor image and a layer of GammaOS services on top. Verified from the image:

- Android 13, LineageOS 20.0, build `TQ3A.230901.001`, **security patch
  2024-06-05**, `userdebug`, `test-keys`.
- **Magisk 27.0** preinstalled, SELinux set permissive at first boot.
- **Daijisho + RetroArch** plus a complete emulator stack installed on first
  boot (PPSSPP, DraStic, Flycast, M64Plus FZ, Aurora Store, MiXplorer, Firefox).
- GammaOS services for **performance modes**, **fan control**, **analog
  calibration**, **button remapping**, **Deep Sleep**, **DC dimming**, and a
  virtual **Xbox 360 gamepad** (`gammapad`).
- **No Google apps in Lite**; Full includes GApps/Play Store.
- **No OTA updater** on v1.0.0 (OTA starts at v1.3.x on other devices).
- **Fingerprint is disabled** (the HAL is deliberately unbound at boot).
- **Widevine L3 only**, unlocked bootloader, test-keys → no HD streaming, no
  banking/Play Integrity.

### Why flash it at all

| Stock | GammaOS Next |
|---|---|
| AYA Space launcher, AYA apps, background services | Clean LineageOS, Daijisho, no AYA bloat |
| No performance profiles | Max / Normal / Power Save, one tile |
| AYA fan/light app | Fan tile + automatic thermal curve |
| No system-level button remap | ABXY swap, stick invert, D-pad↔stick, mapping editor |
| Locked bootloader, no root | Unlocked, Magisk 27, scoped storage relaxed |
| Manual emulator setup | RetroArch + 152 cores + Daijisho preconfigured |
| Fingerprint, mic, AYA extras | Fingerprint and mic lost; no video out either way |

If you need fingerprint, banking apps, HD Netflix or AYANEO's own utilities,
stay on stock. If you want the best emulation handheld this hardware can be,
GammaOS is the right base.

---

## 2. Choose your build

GammaOS ships two images. They are not interchangeable after installation; you
must reflash to switch.

| | **Lite** | **Full** |
|---|---|---|
| Google Play / Play Services | no | yes |
| App source | Aurora Store (included) | Play Store + Aurora |
| RAM/background load | lowest | higher |
| Boot/setup | faster | first boot needs a reboot |
| Size (download) | 1.89 GB | 2.08 GB |
| Best for | emulation, battery, offline device | Play purchases, account sync, apps that require GMS |
| Apps that break without GMS | Xbox Game Pass, some Android games, Google backups, YouTube app | — |

**Recommendation:** **Lite** for a dedicated emulation handheld. It is the
leaner, cooler, longer-running build, and everything in §8 works without Google.
Choose **Full** only if you specifically need the Play Store or a GMS-dependent
app.

A 6 GB unit benefits most from Lite. An 8 GB unit can run Full comfortably, but
still pays a battery/standby cost. On a 6 GB unit, Full plus a heavy emulator is
tight; Lite is strongly recommended.

---

## 3. Before you start

### Time, tools, risk

- **Time:** 45–75 minutes including downloads; the flash itself is ~15 minutes.
- **PC:** Windows 10/11 x64 is the supported path (the official flasher is a
  `.bat`). Linux/macOS work via the manual commands in §5.5.
- **Cable:** a known-good USB-C **data** cable. Charge-only cables cause most
  "device not found" reports.
- **Disk:** ~10 GB free for the archive + extraction.
- **Tools:** 7-Zip 23+, ADB & Fastboot++ v1.1.1 (or Google platform-tools)
  with **fastboot 35.0.1**, and a MediaTek USB VCOM driver. The Micro archive
  contains **only** the five images and two `.bat` files — the tools are separate
  downloads (see below).
- **Power:** above 50 %, charger connected for the flash if possible.

Risks, plainly:

- Unlocking **erases** the device.
- It voids the warranty in practice and breaks Play Integrity, banking apps and
  HD DRM.
- A failed flash is recoverable with the stock SP Flash Tool package, but only
  if you downloaded it **before** you start.
- Do not cross-flash Micro and Classic stock packages.

### Back up, and remove the account

1. Copy anything you care about off the device:
   ```sh
   adb pull /sdcard/ROMs
   adb pull /sdcard/RetroArch
   adb pull /sdcard/PSP
   ```
   or just eject the microSD and copy it on the PC.
2. **Remove the Google account** (Settings → Passwords & accounts) and **remove
   the screen lock** (set to None). This avoids FRP (Factory Reset Protection)
   asking for the previous account after the wipe.
3. Note the model and stock build number (Settings → About phone) in case you
   need support or the correct stock package.

### Download the stock package first

This is your parachute. Do it now, not after a bad flash.

| Model | Package | Link |
|---|---|---|
| Pocket Micro | *AYANEO Pocket MICRO System Upgrade Package and Flashing Tool_20241120.zip* (~1.7 GB) | <https://drive.google.com/file/d/1KPpVTWkue0KbxrzvCuRpUPOFeTn5LWHI/view> |
| Pocket Micro Classic | *System upgrade installation package and flash tool* v20250924 | via AYANEO/DROIX supplier resources: <https://wiki.droix.store/sources/ayaneo-pocket-micro-classic-supplier-resources> |

The package contains `Flashing Tool/SP_Flash_Tool_V6/SPFlashToolV6.exe`, the
scatter file and all images. Keep it on the PC and keep the archive, not just the
extracted folder.

### Download GammaOS

| Build | File | Bytes |
|---|---|---:|
| Lite | `AYANEO_Pocket_Micro_GammaOSNext_Lite_v1.7z.001` | 1,891,589,163 |
| Full | `AYANEO_Pocket_Micro_GammaOSNext_Full_v1.7z.001` | 2,080,491,339 |
| Optional | `experimental-ktr1-malidriver-r38p1.zip` | 66,529,187 |

From: <https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-AYANEOPOCKETMICRO>

The archive is password-protected; the password is in the release-notes body
(Patreon exclusivity ended 13 September 2025). At the time of writing it is
`hsVyphvQdyNGG5BNoNcrO9s4DTqiquBFV7U47Ikw63uG4kUbt3`; if that fails, re-read the
release body — the author may rotate it. Verify the Lite hash:

```sh
sha256sum AYANEO_Pocket_Micro_GammaOSNext_Lite_v1.7z.001
# 98e0a0feea9f94c1260b10bc74b91a0f84b6f079b35b69ca1e871363b5afceb0
```

Full hash: see [firmware/NOTES.md](firmware/NOTES.md).

Extract with 7-Zip to a **short, local, ASCII path** such as `C:\micro`. Do not
extract into OneDrive, Desktop or a path with spaces; the `.bat` scripts and
fastboot are happier without it. You should end up with:

```
C:\micro\AYANEO_Pocket_Micro_GammaOSNext_Lite_v1\
    FlashPartitions.bat
    EraseUserData.bat
    flash\boot_custom.img
    flash\system_custom.img
    flash\vbmeta_custom.img
    flash\vendor_boot_custom.img
    flash\vendor_custom.img
```

### Install the tools (Windows)

> The GammaOS wiki's prerequisites mention an `MTK_USB_DRIVER` folder "in the
> release archive". The Pocket Micro v1 archive does **not** contain it — the
> archive has only the images and the two `.bat` files. Download the tools
> separately; the stock package also contains a working MediaTek driver.

1. Install **ADB & Fastboot++ v1.1.1** from
   <https://github.com/K3V1991/ADB-and-FastbootPlusPlus/releases>. It installs
   into `C:\Program Files (x86)\ADB & Fastboot++`, which is exactly where
   `FlashPartitions.bat` looks first. Alternative: Google platform-tools
   **r35.0.1** from
   <https://dl.google.com/android/repository/platform-tools_r35.0.1-win.zip>.
2. Install the **MediaTek USB VCOM driver**. It is in the stock package under
   `Flashing Tool` (look for a `Driver`/`MTK_Driver` folder), or use
   `Mediatek_Driver_Auto-Installer_5.1632.00.exe` as referenced by the wiki.
3. Open a new Command Prompt and check:
   ```bat
   where fastboot
   fastboot --version
   ```
   It must say **35.0.1**. If it says 36.x, uninstall the newer platform-tools
   or fix `PATH`; 36.x breaks the vbmeta step (see §10).
4. Install the Google USB driver for the fastbootd interface: it is the driver
   that saves you at Step 5. Get it from Android Studio's SDK manager
   (`extras;google;usb_driver`) or the standalone Google USB Driver ZIP. You will
   point Device Manager at `android_winusb.inf` if fastbootd is not detected.

Linux/macOS: install **platform-tools 35.0.1** explicitly (distro packages are
often 36.x now):

```sh
# Linux
wget https://dl.google.com/android/repository/platform-tools_r35.0.1-linux.zip
unzip platform-tools_r35.0.1-linux.zip -d ~/android
export PATH="$HOME/android/platform-tools:$PATH"
fastboot --version

# macOS (Intel/Apple Silicon)
brew install --cask android-platform-tools   # check the version!
# if it is 36.x, use the pinned build instead:
curl -O https://dl.google.com/android/repository/platform-tools_r35.0.1-darwin.zip
```

On Linux, add udev rules for MediaTek and Google so you do not need `sudo`:

```
# /etc/udev/rules.d/51-android.rules
SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", MODE="0666", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"
```

then `sudo udevadm control --reload-rules && sudo udevadm trigger` and replug.

---

## 4. Unlock the bootloader

### 4.1 Enable the switches

1. Settings → About phone → tap **Build number** seven times.
2. Settings → System → **Developer options**.
3. Enable **USB debugging**.
4. Enable **OEM unlocking**. If it is greyed out, connect to Wi-Fi, let the
   device sit a minute, or sign into a Google account temporarily; some units
   require one online check.
5. Reboot once into stock and confirm **OEM unlocking is still on**. This step
   prevents the `Prohibit unlock operation` loop.

### 4.2 Set the button layout

Set the controller layout to **Xbox** (A at the bottom, B on the right) in AYA
Space before flashing — some AYA builds call this the **English layout**. GammaOS
assumes an Xbox layout; if you flash in Nintendo layout, A/B will feel swapped
until you change it in the ABXY tile. This is cosmetic but confusing during
setup.

### 4.3 Connect and authorize

Plug into a rear USB 2.0 port, not a hub. On the Micro, accept **Allow USB
debugging** and tick **Always allow**.

```sh
adb devices
# List of devices attached
# <serial>   device
```

If the list is empty, try letting the screen turn off and check again — several
owners only get an adb connection with the screen off (upstream #191). Other
fixes are in [TROUBLESHOOTING.md](TROUBLESHOOTING.md#device-not-detected).

### 4.4 Unlock

```sh
adb reboot bootloader
# wait ~10 seconds for the bootloader USB interface
fastboot devices
# <serial>   fastboot

fastboot flashing unlock
```

If `adb reboot bootloader` is unavailable (no OS, no debugging), the hardware
path is: hold **Volume Up + Power** until the Android robot appears, press
**Power + Volume Up** again, and choose **Enter fastboot**.

Watch the device. A confirmation screen appears; press **Volume Up** within about
three seconds. Expected output:

```
(bootloader) Start unlock flow
OKAY [  3.058s]
Finished. Total time: 3.067s
```

The device wipes itself and reboots with an **"Orange State"** warning. That
warning is normal forever after unlocking; it means the bootloader is unlocked,
not that anything is broken.

Confirm:

```sh
fastboot getvar unlocked
# unlocked: yes
```

Then **boot stock once** and let it finish. Some units only complete the unlock
state after a full boot; skipping this is a common cause of "No Valid OS found"
after flashing (see upstream #34 and #38).

> If the Volume Up prompt never appears, or you get `Prohibit unlock operation`,
> stop and fix it before flashing. See
> [TROUBLESHOOTING.md](TROUBLESHOOTING.md#unlock-prompt-never-appears).

---

## 5. Flash GammaOS Next

### 5.1 The one rule

**fastboot 35.0.1, unlocked = yes, and fastbootd must actually appear.** Every
reported boot loop traces back to one of those three.

If the device is already running GammaOS, skip §4 (it is already unlocked) and
use §5.4 to reflash without wiping.

### 5.2 Windows (supported path)

1. Close every other adb/fastboot/phone-manager window (Phone Link, Samsung
   Smart Switch, Android Studio, BlueStacks).
2. Open `C:\micro\AYANEO_Pocket_Micro_GammaOSNext_Lite_v1`.
3. Double-click **`FlashPartitions.bat`**.
4. It lists the device and asks `Proceed with installation? (Y/N)`. Type `Y`.
5. If the bootloader is locked it offers to unlock; let it, and press Volume Up
   on the device.

Then watch the eight steps. This is what success looks like:

| Step | What it does | Expected output | Time |
|---|---|---|---|
| 1 | Disable verified boot | `Rewriting vbmeta struct at offset: 0`, then `Sending 'vbmeta_a'` / `Writing 'vbmeta_a' OKAY` | <1 s |
| 2 | Boot image (slot A) | `Sending 'boot_a' (65536 KB) OKAY` | ~2 s |
| 3 | Boot image (slot B) | `Sending 'boot_b' ... OKAY` | ~2 s |
| 4 | Vendor boot | `Sending 'vendor_boot_a' ... OKAY` | ~2 s |
| 5 | Reboot to **fastbootd** | device shows red **fastbootd**; fastboot re-detects | 5–30 s |
| 6 | Delete logical partitions | ten `Deleting '...' OKAY` lines | <5 s |
| 7 | System image | 57 sparse chunks, `Sending sparse 'system' n/57 ... OKAY` | ~3 min |
| 8 | Vendor image | 13 sparse chunks | ~1 min |

**Step 1 must not say `Failed to find AVB_MAGIC at offset: 0`.** If it does, you
are on fastboot 36.x; stop, install 35.0.1, and start over — see §10 and
[TROUBLESHOOTING.md](TROUBLESHOOTING.md#failed-to-find-avb_magic-at-offset-0).

When the script prints `Installation complete`:

1. Run **`EraseUserData.bat`**. This is required for a clean install; skip it
   only when upgrading from an existing GammaOS install.
2. Press the **Power** button once to reboot.

Do not unplug during Steps 7–8. If a step appears frozen for more than ~10
minutes, look at the device screen before touching anything: a red `fastbootd`
screen plus a stuck PC means a driver problem, not a dead device — see
[TROUBLESHOOTING.md](TROUBLESHOOTING.md#step-5-failed-to-boot-into-userspace-fastboot).

### 5.3 What EraseUserData does

```
fastboot -w
fastboot erase userdata
```

`-w` erases userdata, metadata and cache. This removes the stock userdata that
GammaOS cannot use and prevents a first-boot loop.

### 5.4 If you are upgrading GammaOS → GammaOS

Run only `FlashPartitions.bat`, not `EraseUserData.bat`, to keep apps and saves.
(There is no newer Micro build today, but this is the procedure if one appears.)

### 5.5 Linux and macOS (manual, same commands)

There is no `.sh` in the release. Run the exact sequence from
`FlashPartitions.bat`:

```sh
cd /path/to/AYANEO_Pocket_Micro_GammaOSNext_Lite_v1

adb reboot bootloader
fastboot devices
fastboot getvar unlocked          # must be "yes"
fastboot flashing unlock          # only if locked; press Volume Up

fastboot --disable-verity --disable-verification flash vbmeta flash/vbmeta_custom.img
fastboot flash boot flash/boot_custom.img
fastboot flash boot_b flash/boot_custom.img
fastboot flash vendor_boot flash/vendor_boot_custom.img

fastboot reboot fastboot
fastboot getvar is-userspace      # must be "yes" (you are in fastbootd)

for p in system_a-cow system_b-cow system_ext_a system_ext_b \
         product_a product_b system_ext_a-cow system_ext_b-cow \
         product_a-cow product_b-cow; do
  fastboot delete-logical-partition "$p"
done

fastboot flash system flash/system_custom.img
fastboot flash vendor flash/vendor_custom.img

fastboot -w
fastboot erase userdata
fastboot reboot
```

`scripts/flash-linux.sh` wraps this with a dry run, an unlock check, a
fastboot-version check, a fastbootd check and logging:

```sh
./scripts/flash-linux.sh /path/to/release            # dry run
./scripts/flash-linux.sh --yes --erase /path/to/release
```

It is intentionally conservative: it refuses fastboot 36.x and refuses to
continue if `is-userspace` is not `yes`.

### 5.6 First boot

- GammaOS logo for **5–10 minutes**. The Full build needs one reboot after setup
  to unlock the Android UI — that is documented; do it when prompted.
- Setup wizard: language, time zone, Wi-Fi.
- **Analog calibration**: leave the sticks centred, then move them through their
  full range when asked. You can re-run it later from the GammaAnalog app or the
  calibration tile.
- "Configuring GammaOS Next…" installs the emulator stack. Do not power off.
- Reboot when prompted, then Daijisho appears.

If it sits on the logo for 20+ minutes, see
[TROUBLESHOOTING.md](TROUBLESHOOTING.md#stuck-on-the-gammaos-logo).

---

## 6. First boot and verification

Run these before you install a single game. Expected values are from the image.

```sh
adb shell getprop ro.lineage.version              # GammaOS_Next_v1
adb shell getprop ro.build.version.release        # 13
adb shell getprop ro.build.version.security_patch # 2024-06-05
adb shell getprop ro.sf.lcd_density               # 200
adb shell getprop ro.product.vendor.device        # Pocket_Micro
adb shell getprop persist.sys.disable_32bit_mode  # 1
adb shell getenforce                              # Permissive
```

Check the stack:

```sh
adb shell pm list packages | grep -E \
 'retroarch|daijishou|ppsspp|drast|flycast|mupen|aurora|magisk|analog'
```

You should see:

```
com.aurora.store
com.dsemu.drastic
com.flycast.emulator
com.magneticchen.daijishou
com.retroarch.aarch64
com.topjohnwu.magisk
com.gamma.analogcalibrator
org.mupen64plusae.v3.fzurita
org.ppsspp.ppsspp
```

Hardware checks:

- [ ] Wi-Fi connects and survives sleep.
- [ ] Bluetooth pairs with headphones/controller.
- [ ] Speakers play; USB-C DAC plays; no 3.5 mm jack (by design).
- [ ] Charging works; LED is on with the screen (see §10) — cosmetic.
- [ ] Both sticks and every button register in a gamepad tester.
- [ ] microSD mounts; `/sdcard/ROMs` exists.
- [ ] Magisk app opens and reports **27.0**; grant root when asked.

Then run the read-only audit and keep the output:

```sh
./scripts/verify.sh | tee verify-$(date +%F).txt
```

---

## 7. Tuning

The goal is not "maximum benchmark score". It is a device that runs cool, lasts
a flight, boots fast, and puts the right emulator on screen with the right
scaling. The full tables live in [TUNING.md](TUNING.md); this is the decision
layer.

### 7.1 Performance mode: the one setting that matters

The Performance tile cycles **Max / Normal / Power Save**. Read the actual
frequencies before choosing:

| Mode | CPU | GPU | Use for |
|---|---|---|---|
| Max | all cores pinned at max | **1.1 GHz fixed** | GameCube, Wii, PS2, 3DS, shader-heavy PSP |
| Normal | dynamic, up to max | **1.1 GHz fixed** | PSP, DS, N64, Saturn, Dreamcast |
| Power Save | A55 0.5–1.0 GHz, A76 725 MHz | **390 MHz fixed** | GB/GBC/GBA/NES/SNES/Genesis/PS1 |

The counter-intuitive part: **Normal pins the GPU at maximum**, exactly like Max.
If you wonder why the fan spins during a 2D game, this is why. Power Save is the
only mode that lowers the GPU, and for 2D systems it is more than fast enough.

Suggested mapping (also in [TUNING.md](TUNING.md#7-per-system-emulator-reference)):

- 8/16-bit, PS1, arcade → **Power Save**
- NDS, N64, Saturn, Dreamcast, most PSP → **Normal**
- GameCube/Wii/PS2, hard PSP titles → **Max**
- Streaming → **Normal** (hardware decode does the work)

### 7.2 Fan

Fan tile → `auto` is the right default. It is off below 50 °C CPU / 45 °C GPU,
steps to 40 % above that, and 99 % above 60 °C / 55 °C. If you play in a quiet
room, `cool` (40 %) is a good fixed choice; `max` is loud. The fan is forced off
when the screen is off.

Do not block the rear vent. Fabric, beds and thick cases are the enemy.

### 7.3 Sleep and standby

- Turn on the **Deep sleep** tile. It freezes background apps, offlines CPUs 1–7,
  turns the LED off and suspends when the screen goes off.
- GammaOS also runs an unconditional `enforcesleep` service that suspends to RAM
  5 seconds after the screen sleeps and the charger is unplugged.
- Turn Wi-Fi and Bluetooth off for long standby; they are the usual reason a
  "sleeping" Android device loses 10 % overnight.
- Measure once: `adb shell dumpsys batterystats --reset`, sleep 8 h, then read
  the stats. Around 1 %/hour is normal.
- If Bluetooth controller reconnects slowly after wake, Deep sleep is the cause;
  disable it for that session.

### 7.4 Display

- Default density is **200** (768 × 512 dp). If text is too small, `adb shell wm
  density 240` gives 640 × 427 dp; reset with `wm density reset`.
- **DC dimming** is extra-dim, not true DC dimming: it lowers brightness and
  washes colours. Use it at night only.
- **LiveDisplay** (Settings → Display → LiveDisplay) has colour temperature and
  picture adjustment. Leave it neutral for games; use the night mode for reading.
- Keep auto-rotate off and landscape locked; the **Rotation** Quick Settings tile
  can force landscape for apps that ignore it.
- No video out. Streaming *to* the device is the only big-screen option.

### 7.5 Input

- Run the calibration wizard once; re-run it from GammaAnalog if a stick drifts.
- Deadzone: start at 0; raise to 5–10 % only if a stick drifts.
- Sensitivity: leave at 100 % for emulators; some players like 110–125 % for
  racing.
- ABXY swap, D-pad↔stick, and stick inversion are one-tap tiles.
- The Mapping editor tile is the UI for `/data/GammaPad/MAPPINGS`; this is how
  you turn the AYA/extra buttons into gamepad inputs.
- Double presses are a known open issue (#349). Test early, while you can still
  return the unit.

### 7.6 USB, storage and file transfer

- The virtual gamepad owns USB. Turn **off** the USB controller tile to get MTP,
  or `adb shell setprop persist.gammaos.usbcontrollerswitch off`.
- For bulk ROMs, use a microSD reader or `adb push`; MTP over USB 2.0 is slow.
- Format the microSD as **exFAT** (portable storage). Keep `/sdcard/ROMs/<system>`
  as the single library root so Daijisho and RetroArch agree.
- Keep 10 % of internal storage free; Android needs it for updates, shaders and
  save states.
- Scoped storage is relaxed in this build, so emulators can read the SD card
  without SAF gymnastics. If an app still cannot see a folder, grant
  "All files access" in its app info.

### 7.7 Battery and thermals

- 2600 mAh: expect ~3 h of heavy 3D, 5–6 h mixed, 6–8 h of GBA in Power Save.
- Charge while powered off for the fastest fill. Avoid heavy 3D while charging;
  the device gets hot and the battery takes the hit.
- Normal mode pins the GPU, so it runs warmer than the workload suggests. Power
  Save for 2D is the single best thermal fix.
- Keep the fan auto; do not disable it during 3D.

### 7.8 Audio

No 3.5 mm jack. Options:

- **USB-C DAC** (Apple dongle, Google dongle, any UAC device). Works with wired
  IEMs and headphones.
- **Bluetooth**: SBC/AAC only. Good enough for games; not audiophile. Bluetooth
  adds latency (typically 100–200 ms), so use a USB-C DAC for rhythm games and
  fighting games.
- Speakers are small and thin; the device is not a boombox. GammaOS has no
  GammaEQ on this build. Use **Wavelet** (free, no root) for a system-wide EQ and
  AutoEQ profiles if you care.
- For emulators, keep RetroArch's audio latency at 64 ms; raise it only if you
  hear crackling, and never above ~96 ms for action games.

### 7.9 Privacy and security

This is a `userdebug`, `test-keys`, permissive-SELinux build with an unlocked
bootloader. Treat it as a handheld console, not a phone:

- No banking, no password manager vault, no work accounts.
- Play Integrity and HD DRM will fail; Netflix/Disney+ are SD at best.
- ADB over TCP port 5555 is preconfigured in the vendor props. Turn off USB
  debugging when you are done, and do not leave the device on untrusted Wi-Fi
  with debugging enabled.
- Install APKs from known sources; Aurora Store is included, Play Store only on
  Full.
- Do not "fix" Play Integrity with random Magisk modules unless you enjoy
  reflashing.

### 7.10 Final polish

- Turn on **Do Not Disturb** for gaming sessions; Android notifications over a
  full-screen emulator are the main immersion killer.
- Keep the battery percentage in the status bar (GammaOS enables it) and set
  screen timeout to 5 minutes for menu-heavy setup, 2 minutes for daily use.
- If you transfer large libraries over USB, enable *Stay awake while charging* in
  Developer options for the duration.
- Set a **Private DNS** (e.g. `dns.adguard.com`) if you use the browser; it has
  no effect on emulation.
- Keep a known-good USB-C cable and a charged power bank in the case. The 2600
  mAh battery is the device's weakest spec.

---

## 8. The emulator stack

> **Classic owners:** the Classic has no analog sticks. Everything here applies,
> but N64, PSP 3D, Dreamcast and GameCube titles that need a stick are limited to
> what the D-pad can do (or an external Bluetooth controller). The 2D systems,
> PS1 (D-pad), DS (touch) and arcade are unaffected.

### 8.1 What is already installed

First boot installs a full, working stack:

| App | Version | Role |
|---|---|---|
| RetroArch (64-bit) | bundled aarch64 | everything pre-PSP, plus N64/PS1/DC/Saturn cores |
| Daijisho | 4.12 | frontend, set as home |
| PPSSPP | 1.18.1 | PSP |
| DraStic | r2.6.0.4a | NDS (fast) |
| Flycast | release | Dreamcast |
| M64Plus FZ | 3.0.335 | N64 |
| Aurora Store | 4.6.2 | app store for Lite |
| MiXplorer | 6.64.3 | file manager |
| Firefox | 139 | browser |
| GammaAnalog | — | stick calibration |
| Magisk | 27.0 | root |

RetroArch ships **152 cores**, including mGBA, Gambatte, Snes9x, Nestopia,
Genesis Plus GX, FBNeo, SwanStation, PCSX-ReARMed, melonDS, Mupen64Plus-Next
(GLES3), Dolphin, Flycast, PPSSPP and Yaba Sanshiro. You do not need to download
cores for the systems in this guide.

### 8.2 Folder layout

```
/sdcard/ROMs/<system>/        # gb, gbc, gba, nes, snes, genesis, psx, psp, n64,
                              # dreamcast, saturn, nds, gc, wii, ps2, ...
/sdcard/RetroArch/system/     # BIOS files
/sdcard/RetroArch/saves/      # battery saves
/sdcard/RetroArch/states/     # save states
/sdcard/RetroArch/config/     # per-core overrides (preconfigured)
/sdcard/PSP/                  # PPSSPP saves
```

`/sdcard/ROMs` is seeded with homebrew demos (Apotris, Goodboy Galaxy demo,
Celeste X for PICO-8, Tetris for Game Gear) so you can verify each core before
adding your own library. Do not delete `systems.txt`; Daijisho uses it for
platform names.

Use the right container to save space without slowing anything down: **CHD** for
PS1/PS2, **RVZ** for GameCube/Wii, **ZIP** for cartridge systems. Keep DS/3DS
ROMs uncompressed if the emulator has to seek.

### 8.3 BIOS files

GammaOS ships no BIOS and no commercial ROMs. Dump your own. Put them in
`/sdcard/RetroArch/system/` (PS1/Saturn/Dreamcast) and in the standalone app's
folder for DraStic/PS2.

| System | Files |
|---|---|
| PS1 | `scph5500.bin` (JP), `scph5501.bin` (US), `scph5502.bin` (EU) |
| Saturn | `sega_101.bin`, `mpr-17933.bin` |
| Dreamcast | `dc_boot.bin`, `dc_flash.bin` (in `system/dc/`) |
| NDS | `bios7.bin`, `bios9.bin`, `firmware.bin` |
| PS2 | `scph70012.bin` (US) or your region |

Without the PS1 BIOS, SwanStation will not boot; PCSX-ReARMed can use HLE but
compatibility suffers. This is the single most common "PS1 doesn't work" cause.

### 8.4 RetroArch: settings that matter

GammaOS preconfigures per-core overrides in `/sdcard/RetroArch/config/`. The
shipped values are a good baseline; these are the changes worth making.

**Global**

- Video driver: **gl** (default; Mali GL is more stable than Vulkan for 2D cores).
- Threaded video: **ON**.
- VSync: **ON**.
- Integer scale: **ON** for 2D systems.
- Audio latency: 64 ms (raise to 96 if crackling).
- Menu: Ozone is fine at 960 × 640; RGUI is faster but uglier.
- Hotkeys: Home/Back is the modifier. Short press = menu, long press = save &
  quit, L3+R3 = menu. Hotkey+L1 slow motion, +L2 load state, +R2 save state, +R1
  fast-forward, +X FPS, +Y screenshot.
- Run-ahead: **1 frame** for NES/SNES/GB/GBA sharpens input latency; turn it off
  for PS1/N64/Dreamcast, where it costs too much.
- Rewind: 10-second buffer on 8/16-bit only. It is cheap there and a lifesaver
  for platformers.

**Per system**

| System | Core | Settings |
|---|---|---|
| GB/GBC | Gambatte | `gb_colorization=internal`, TWB64 palette; integer 4× |
| GBA | mGBA | integer 4× exactly; `mgba_use_bios=ON`; colour correction OFF for brightness, ON for accuracy |
| NES | Nestopia / Mesen | `cxa2025as` palette; 2× integer |
| SNES | Snes9x | 4:3, 2× integer; SuperFX overclock only for Star Fox |
| Genesis/SMS/GG | Genesis Plus GX | 4:3, 2× integer |
| Arcade | FBNeo | 2× integer; hiscore data already in `system/fbneo` |
| PS1 | SwanStation | BIOS; 2× (640×480) or 3×; PGXP on (shipped); 4:3 |
| N64 | M64Plus FZ (standalone) | GLideN64, 2×, per-game frame buffer |
| Saturn | Yaba Sanshiro 2 (install) | 1×, frame skip for hard titles |
| Dreamcast | Flycast | Vulkan/GL, 1×–1.5×, per-pixel alpha |
| PSP | PPSSPP | Vulkan, 2× = 960×544 |
| NDS | DraStic | 2×, hybrid layout |
| GC/Wii | Dolphin (install) | Vulkan/GL, 1×, skip EFB access |
| PS2 | NetherSX2 (install) | Vulkan, 1×, EE 75 %, MTVU |
| 3DS | Azahar (install) | 1×, async shaders |

### 8.5 Scaling: get this right and everything looks expensive

- **GBA is the hero**: 240 × 160 × 4 = 960 × 640. Integer scale, 1:1 aspect, no
  shader needed. It fills the panel exactly.
- **PSP**: 480 × 272 × 2 = 960 × 544. Two times, tiny bars, looks native.
- **4:3 systems**: 320 × 240 × 2 = 640 × 480, pillarboxed. A 2.66× scale fills
  the height (853 × 640) and is still pillarboxed; 3× fills the width (960 × 720)
  but crops the top/bottom. Use 2× integer unless you hate the bars.
- **NDS**: 256 × 192 × 2 = 512 × 384 per screen. Two stacked at 2× are 768 px
  tall — taller than the 640 px panel — so use a hybrid layout (one large, one
  small) or stack at ~1.6×.
- **PS1**: 2× for integer crispness; 3× renders at 960 × 720 and is downscaled to
  the panel, which looks sharper in 3D but slightly soft in 2D.

Shaders: the image ships the standard RetroArch GLSL/Slang sets plus
**Sharp-Shimmerless** (`/data/data/com.retroarch.aarch64/shaders/Sharp-Shimmerless`).
Use `shaders_slang/Sharp-Shimmerless/shaders_slang/sharp-shimmerless.slangp` (or
the GLSL variant), `zfast_crt` or `crt-geom`. The shipped `mGBA.slangp` points at
a root-level `SHARP_SHIMMERLESS.slangp` that does not exist; if RetroArch
complains, reselect the preset from the real path. Skip heavy CRT shaders on 3D
systems; the G57 can afford them on 2D only.

### 8.6 Standalone emulators: the settings that actually help

**PPSSPP** — the best showcase on this device.

- Backend: Vulkan (fall back to OpenGL if a game glitches).
- Rendering resolution: **2×** (960 × 544).
- Buffered rendering ON, frameskip 0, VSync ON.
- Lazy texture caching ON, fast memory ON, software skinning ON.
- Multithreaded ON, I/O on thread ON.
- For hard titles: disable "slow effects", lower to 1×, or use "frameskip 1".

**DraStic** — fastest DS.

- Run the setup, point it at your BIOS/firmware.
- Frameskip 0, threaded 3D ON, audio latency 1.
- Layout: hybrid (one large + one small); two screens at 2× stacked are taller
  than the panel, so a full-size vertical stack needs ~1.6×.
- Hi-res 3D OFF for speed; ON only for lightweight games.

**Flycast** — Dreamcast.

- Vulkan (or GL), per-pixel alpha ON, framebuffer emulation ON for games that
  need it.
- 1× for compatibility; 1.5× if the game holds 60.
- BIOS in `system/dc/`; VMU saves are per-game in the app data.

**M64Plus FZ** — N64.

- Profile: GLideN64-Fast or GLideN64-Accurate; 2× resolution.
- Frame buffer emulation: off for speed, on for games with pause menus/effects.
- Per-game profiles are worth it: Mario 64/Kart are easy, Conker/Rogue Squadron
  are not.

**Dolphin** — GameCube/Wii.

- Install the latest Android build from dolphin-emu.org (Lite) or Play Store
  (Full).
- Backend: try Vulkan, then OpenGL; Mali drivers are picky.
- 1× resolution, "Compile Shaders Before Starting" ON, "Skip EFB Access from
  CPU" ON, "Ignore Format Changes" ON, "Store XFB Copies to Texture Only" ON,
  texture cache Fast.
- Emulated CPU clock 60–80 % for hard games; expect 20–30 fps in demanding
  titles, 60 in light ones. Use RVZ images.
- Set **Config → GameCube → Fallback Region = NTSC-U** if a homebrew DOL stops
  with "Unsupported video mode / ensure your system is using NTSC or EURGB60".

*Controller mapping on the Pocket Micro (already applied).* Dolphin's Android
build has no per-button screen in the normal settings list; each binding is set
via the row's ⋮ button (**Configure Input → Expression**). Current
`GCPadNew.ini`:

| GC pad | Pocket Micro |
|---|---|
| A / B / X / Y | face buttons |
| Z | R1 |
| Start | Start |
| Main Stick | left stick |
| L (digital + analog) | L1 (analog: L2 axis) |
| R (digital + analog) | R2 analog axis |
| C Stick / D-Pad | touch overlay (physical D-pad is not readable by Dolphin on this build) |

Keep **Overlay Controls** on for Dolphin (in-game Back → Overlay Controls) so
the C-stick and D-pad remain available; the overlay can be toggled per game.

**NetherSX2** — PS2, experimental.

- Install NetherSX2 (patched AetherSX2), supply a BIOS.
- Vulkan, 1×, EE cycle rate 75 %, EE cycle skip Mild, MTVU ON, Instant VU1 ON,
  fast memory ON, texture preloading Full, hardware download Unsynchronized.
- Expect easy titles (FFX, DQ8, Persona 3/4, Kingdom Hearts) to be playable and
  heavy titles to be a slideshow. Mali Vulkan glitches are common; test per game.

**Azahar** — 3DS, experimental.

- Needs AES keys and system files from your own 3DS.
- 1×, async shaders; expect 15–30 fps in most 3D titles. Play 2D/light titles.

**Yaba Sanshiro 2** — Saturn.

- BIOS required; 1×; frame skip 1 for hard titles; use the interpreter for
  compatibility if the recompiler glitches.

**DuckStation** — PS1 alternative.

- Better per-game settings and RetroAchievements than SwanStation; 2×/3×, PGXP,
  24-bit, nearest texture filtering.
- Needs the same PS1 BIOS. Use it if a game misbehaves in SwanStation.

### 8.7 Frontend: Daijisho (default) or ES-DE

**Daijisho** is preconfigured and set as home. To make it yours:

1. Settings → Platforms → enable the systems you own.
2. For each platform, set the player: RetroArch core or standalone app.
3. Point the ROM path at `/sdcard/ROMs/<system>`.
4. Sync; scrape artwork (ScreenScraper account optional).
5. Theme: the shipped red/dark theme is fine; "Apps" page gives you Android
   games and streaming apps alongside consoles.
6. Widgets: a "Recently played" row is the most useful addition on a 3.5"
   screen.

**ES-DE** is a paid Android app and a nicer library for large collections. If
you use it on GammaOS, install the **GammaOS ES-DE Fix** Magisk module from the
repo (`MAGISK_ES-DE_fix.zip`): it bind-mounts the themes because this kernel's
SELinux/permissive combination breaks some POSIX operations ES-DE relies on.
Install it in Magisk, reboot, then point ES-DE at `/sdcard/ROMs`.

### 8.8 Streaming: the killer app for a device with no video out

The Micro cannot output video, but it is a great streaming client: Wi-Fi 5,
hardware H.264/HEVC decode, a 960 × 640 screen and real controls.

- **Moonlight + Sunshine** (PC): 720p60, 10–20 Mbps, H.264, no HDR. Use 5 GHz.
  This is the best experience.
- **Xbox Cloud Gaming**: needs Game Pass Ultimate and Google services → **Full**
  build.
- **PSPlay / Chiaki-ng** (PS4/PS5): 720p, H.264, ~30–50 ms on good Wi-Fi.
- **Steam Link**: 720p, hardware decode.
- **GeForce Now**: via APK; GMS-dependent, so usually Full only; 720p.

Set the host to 720p/60, cap bitrate around 15 Mbps, disable HDR, and keep the
device close to the AP. Streaming is also the coolest, quietest way to play AAA
games on this hardware.

### 8.9 Android games and ports that fit the screen

Native Android games that work well with controls and a 3:2 panel:

- Balatro, Slay the Spire, Into the Breach, Vampire Survivors
- Dead Cells, Hades, TMNT: Shredder's Revenge, Streets of Rage 4, Sonic Mania
- Stardew Valley, Terraria, Minecraft
- Grid Autosport, Alien: Isolation (lower settings), Sky Force Reloaded
- Kingdom Rush series, Papers Please, Return of the Obra Dinn

Source ports (sideload; most need game data):

- Ship of Harkinian (Zelda OoT), Super Mario 64 (sm64ex/coopdx)
- GZDoom / Delta Touch (Doom), Quad Touch (Quake), Xash3D (Half-Life)
- AM2R, Sonic Robo Blast 2, DevilutionX (Diablo), OpenTyrian

Winlator/Box64 on a Mali GPU is not worth it (no Turnip driver); skip PC games.

### 8.10 Controllers

- The internal pad enumerates as a **Microsoft Xbox 360 controller**, so every
  emulator and Android game sees a standard layout.
- Bluetooth: 8BitDo, Xbox Series, DualSense all work. Pair in Android settings,
  then map in the emulator if needed.
- USB-C: use an OTG hub for a wired controller or DAC + controller (test OTG with
  your hub; USB 2.0 power is limited, so a powered hub helps).
- Multiple controllers: Android supports them; RetroArch netplay is possible but
  fiddly. Local co-op on one device is the realistic use.

### 8.11 The reference build: what "done" looks like

If you want one target to aim at, this is the configuration this guide considers
the best practical balance of performance, battery, heat and effort.

**System**

- GammaOS Next **Lite**, Magisk 27, stock r32p1 driver (skip the experimental
  driver unless you are benchmarking).
- Fan **auto**; Performance **Power Save** as the default; **Deep sleep** on.
- Density 200 (or 240 if you prefer larger text), animations 0.5×, Wi-Fi/BLE
  background scanning off.
- microSD (512 GB, A2, exFAT) for ROMs; internal storage for saves/states and at
  least 10 GB free.

**Emulators**

- Keep the preinstalled RetroArch (152 cores), PPSSPP 1.18.1, DraStic, Flycast,
  M64Plus FZ.
- Add Dolphin (1×, Vulkan/GL), NetherSX2 (1×, EE 75 %), Yaba Sanshiro 2 (Saturn),
  Azahar (3DS, optional), DuckStation (PS1 alternative).
- BIOS in `/sdcard/RetroArch/system`: PS1 `scph5501.bin`, Saturn
  `sega_101.bin`/`mpr-17933.bin`, Dreamcast `dc/dc_boot.bin` + `dc_flash.bin`;
  DraStic BIOS/firmware in its own folder.
- RetroArch: integer scale on, threaded video on, 4× GBA, 2× 4:3, 2× PSP;
  Sharp-Shimmerless for 2D if you like the look, no shader for 3D.
- Daijisho: only the platforms you actually play, scraped, "Recently played"
  widget, streaming apps on the Apps page.

**A ten-minute acceptance test using the demo ROMs already on the device**

| System | File in `/sdcard/ROMs` | What to check |
|---|---|---|
| GBA | `gba/Apotris.zip` | 4× integer, 60 fps, Power Save |
| GB | `gb/Dangan GB.gb` | palette, 4×, audio |
| SNES | `snes/Dottie Flowers.zip` | 2×, 60 fps, no shimmer |
| Genesis | `genesis/Old Towers.zip` | 2×, audio |
| PS1 | `psx/Hover Racing.chd` | BIOS loaded, 2×, PGXP |
| PSP | `psp/Hot Shots Golf - Open Tee 2 DEMO.PBP` | 2×, 60 fps |
| N64 | `n64/AeroGauge (Japan) (Demo) (Kiosk).n64` | GLideN64, controls |
| Dreamcast | `dreamcast/Hyper Final Fight 3.cdi` | BIOS, 1×, 60 fps |
| NDS | `nds/Pokemon - Diamond & Pearl Version DEMO.zip` | dual-screen layout, touch |
| PICO-8 | `pico8/Celeste X.p8` | core + controls |

If all ten boot and hold frame rate, the device is correctly built. Then add your
own library, scrape it, and set up save sync.

### 8.12 Accessories that actually help

- **microSD**: 512 GB A2 (SanDisk Extreme / Samsung EVO Select). Avoid no-name
  cards; stutter is usually the card.
- **USB-C DAC**: Apple or Google dongle for wired headphones. Any UAC device
  works; avoid DACs that need a special app.
- **Charger**: a reputable 20 W USB-C PD charger and a good cable. The device
  charges slowly; a 100 W charger does not make it faster.
- **Screen protector**: AYANEO's official 3.5" protector (the panel is 3:2, a
  generic 4:3 protector will not fit).
- **Grip/case**: a slim hard shell for transport; a 3D-printed grip makes long
  sessions much better for large hands.
- **Controller**: 8BitDo Micro/Zero 2 for pocketability, Xbox/DualSense for
  streaming at home.
- **microSD reader**: faster and more reliable than MTP for a 100 GB library.

---

## 9. Advanced: root, drivers and automation

Magisk 27.0 is preinstalled. Open the app once and grant root to your tools.

### 9.1 The optional r38p1 GPU driver

The vendor ships Mali **r32p1**. The release includes
`experimental-ktr1-malidriver-r38p1.zip`, a Magisk module that replaces the
mt6789 GLES/Vulkan driver with **r38p1**. It can improve Vulkan behaviour in
Dolphin/PPSSPP and fix some glitches; it can also introduce new ones.

Install:

1. Copy the zip to the device.
2. Magisk → Modules → Install from storage → select the zip → reboot.
3. Verify:
   ```sh
   adb shell su -c 'strings /vendor/lib64/egl/mt6789/libGLES_mali.so | grep -m1 r38p1'
   ```
4. Benchmark one Vulkan game before/after. If it regresses, remove the module:
   ```sh
   adb shell su -c 'rm -rf /data/adb/modules/Gamma_ktr1driver'
   adb reboot
   ```
   Or disable it in the Magisk app. If the device boot-loops, hold **Volume
   Down** during boot for Magisk safe mode, or boot to fastboot/fastbootd and
   re-run `FlashPartitions.bat`.

It is genuinely optional. The stock r32p1 driver is stable; do not install this
on the day you leave for a trip.

### 9.2 Other Magisk modules

- **GammaOS ES-DE Fix** (`MAGISK_ES-DE_fix.zip`) — only if you use ES-DE; fixes
  theme mounting under permissive SELinux.
- **LED off** — see `extras/led-off/` in this project. Cosmetic, optional.
- Avoid "performance" modules that tweak VM/scheduler blindly; GammaOS already
  sets zRAM, swappiness and memory parameters.

### 9.3 Property tuning

All GammaOS knobs are `persist.*` properties, so they survive reboots:

```sh
adb shell su -c 'setprop persist.gammaos.performance_mode powersave'
adb shell su -c 'setprop persist.gammaos.fan_mode auto'
adb shell su -c 'setprop persist.gammaos.ultra_low_power_saving_mode 1'
adb shell su -c 'setprop persist.gammaos.usbcontrollerswitch off'
adb shell su -c 'setprop persist.gammaos.dcdimmingemulation 0'
```

The 32-bit toggle is special: set the property **and** poke the updater, then
reboot:

```sh
adb shell su -c 'setprop persist.sys.disable_32bit_mode 0'
adb shell su -c 'setprop sys.gamma_tweak_update 1'
adb reboot
```

Only do this if a 32-bit-only APK refuses to install. It rewrites
`/vendor/build.prop` and changes the zygote configuration.

### 9.4 Automation (Tasker / MacroDroid)

Because the performance and fan modes are properties, you can switch them per
app with a root shell action:

```
# on app launch
su -c setprop persist.gammaos.performance_mode max
su -c setprop persist.gammaos.fan_mode cool

# on exit
su -c setprop persist.gammaos.performance_mode powersave
su -c setprop persist.gammaos.fan_mode auto
```

This is the clean way to get "Max for Dolphin, Power Save for mGBA" without
touching the tile mid-game. Test that the property change takes effect while the
emulator is running; init starts the corresponding script immediately.

### 9.5 Backups that survive a reflash

- `scripts/backup-saves.sh` pulls RetroArch saves/states/config, BIOS, PSP and
  DraStic data to your PC.
- **Syncthing-Fork** on the device, paired with a PC folder, keeps
  `/sdcard/RetroArch/saves` and `/sdcard/RetroArch/states` in sync. Do not sync
  `ROMs` unless you want the bandwidth hit.
- Keep the GammaOS archive, the stock package and your BIOS files in one folder
  on the PC. Rebuilding the device then takes 30 minutes, not a weekend.

### 9.6 Hardening

- Turn off USB debugging and revoke authorizations when done.
- Use a PIN again after setup if you care about physical security; it does not
  affect the unlocked bootloader.
- Disable unused system apps rather than uninstalling:
  `pm disable-user --user 0 <package>`.
- Do not disable **WebView** unless you accept that in-app browsers and some
  emulator UIs break; it frees RAM but is a blunt instrument.
- `persist.sys.enable_mem_clear` only gates the memallocator service; the 15 s
  `drop_caches` loop is unconditional. To test whether the loop helps or hurts,
  stop it until reboot with `su -c 'setprop ctl.stop drop_caches'` and compare
  app switching. Do not chase this unless you are bored.

---

## 10. Known issues

Full detail and fixes in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

| Issue | Status |
|---|---|
| Fingerprint missing | By design; HAL unbound to save power (#110) |
| Internal mic not working | Open (#327); same on stock per reporter |
| Power LED always on | Cosmetic; init forces it on with screen (#199) |
| Double button presses | Open (#349); no debounce setting |
| No OTA updates | v1.0.0 predates the OTA system; reflash to update |
| Old security patch (2024-06) | Build fact; do not use for sensitive accounts |
| Widevine L3 only | Vendor limitation; SD streaming |
| No video out | Hardware; USB 2.0 only |
| Sleep drain | Improve with Deep sleep + Wi-Fi/BT off |
| Fan noise in Normal | GPU pinned at 1.1 GHz; use Power Save for 2D |
| `Failed to find AVB_MAGIC` | fastboot 36.x; use 35.0.1 |
| Step 5 fastbootd failure | Driver; install Google USB driver manually |
| AYA apps/fan control "missing" | GammaOS does not ship AYA Space/AYASettings |
| No on-screen touch mapping | Not built in; the release notes suggest Mantis Pro |

---

## 11. Maintenance, updates and restoring stock

### 11.1 Updates

There is **no OTA** on this build. To update:

1. Watch <https://github.com/TheGammaSqueeze/GammaOSNext/releases> for a new
   Pocket Micro tag.
2. Download and extract it.
3. Run `FlashPartitions.bat` only (no `EraseUserData.bat`) to keep data.
4. If the release notes say the data layout changed, back up and do a clean
   install.

Do **not** flash another device's GammaOS image (Pocket Air Mini, KT-R1, etc.).
The vendor partition and device tree are device-specific.

### 11.2 Reflash without losing data

`FlashPartitions.bat` rewrites boot/vbmeta/system/vendor but not userdata.
Apps, saves and settings survive. Skip `EraseUserData.bat`. If the device does
not boot afterwards, run `EraseUserData.bat` and set it up again.

### 11.3 Restoring stock

You need the package from §3 and a Windows PC. The tool is MTK's SP Flash Tool
v6, included in AYANEO's package.

1. Extract the stock ZIP to a short path (`C:\micro-stock`).
2. Install the MediaTek USB driver from the package (or the one in the GammaOS
   release).
3. Run `Flashing Tool\SP_Flash_Tool_V6\SPFlashToolV6.exe` as administrator.
   (Skip `FlashToolSelector.exe`; V6 is the one you want.)
4. Click **Choose** (some builds label it **Download-XML** with a folder icon) and
   select `System Upgrade Package\download_agent\flash.xml`. That XML points to
   `../MT6789_Android_scatter.xml` and `DA_BR.bin`, so all partitions and the
   Download Agent come from the package.
5. Set the action to **Download**. **Leave `userdata` checked** for a clean
   return to stock (it wipes). Uncheck it only if you are updating stock and want
   to keep data.
6. Power the Micro **completely off** (hold Power ~15 s if needed).
7. Click **Download first**, then connect USB-C — that is the official order. On
   most units no button combo is needed; if the tool does not see it, unplug,
   hold **Volume Up + Volume Down**, and reconnect while holding them.
8. Wait for the green check. Do not unplug. The device reboots to stock.

SP Flash Tool v6 also has a console mode that the easy bundle uses:

```bat
SPFlashToolV6.exe -f "...\System Upgrade Package\download_agent\flash.xml" -c download
```

It validates the XML/images, scans for the device for **120 seconds**, and
flashes without any clicks. Power the device off, start the command, then plug in
USB. It does not auto-reboot on every build; hold Power if it stays off.

If it fails:

- `BROM ERROR` / no port: reinstall the MTK driver, try another USB 2.0 port and
  cable, disable antivirus, and make sure the device is truly off.
- Device not detected: hold Vol+ and Vol- while plugging in; release after the
  tool shows progress.
- Wrong model package: stop. Micro uses 20241120; Classic uses v20250924.

After stock boots, you can OTA/update it, or unlock and flash GammaOS again.

### 11.4 Relocking the bootloader

Only after a **complete stock restore** and a successful boot:

```sh
adb reboot bootloader
fastboot flashing lock
```

This may wipe data and re-enables verified boot. If any partition is not stock, the
device will refuse to boot. There is no benefit for a GammaOS user; do it only
if you are returning the device and the buyer insists. Most sellers ship
unlocked devices.

### 11.5 Warranty, DRM and resale

- Unlocking voids the warranty in practice; AYANEO may refuse service.
- Widevine stays L3; HD streaming does not come back with relocking.
- Before selling: restore stock, remove accounts, and tell the buyer the
  bootloader was unlocked. Do not promise Play Integrity.

---

## 12. FAQ

**Is GammaOS free?**
Yes. It was Patreon-early-access until 13 September 2025; the release and its
password are public on GitHub now.

**Does it work on the Pocket Micro Classic?**
Yes. The same v1.0.0 image is used; the author and multiple owners confirm it
(#191). The Classic has no sticks, so the analog settings are irrelevant, but
the rest applies.

**Will I lose fingerprint?**
Yes. GammaOS disables it deliberately. There is no supported fix on v1.0.0.

**Will the microphone work?**
No, reported broken and unresolved (#327). Use a USB-C/Bluetooth headset.

**Can I go back to stock?**
Yes, with the SP Flash Tool package. Download it before flashing.

**Is it faster than stock?**
It is leaner and has real performance modes, but Normal pins the GPU at max, so
do not expect magic battery life. Power Save is the mode that changes thermals.

**Can it play PS2/GameCube?**
Some games, with compromises. It is a G99; treat GC/PS2/3DS as bonuses, not the
reason to own it. PSP, DS, N64, Dreamcast and everything below are the sweet
spot.

**Does it support a 1 TB microSD?**
512 GB is the safe, well-tested choice; 1 TB exFAT cards generally work but are
not officially guaranteed. Use a reputable A2 card and format it as portable
storage, not adopted storage.

**Can I use the Play Store?**
Only on the Full build. Lite has Aurora Store.

**Why is there no OTA?**
OTA support starts at GammaOS Next v1.3.x; the Micro is on v1.0.0. Updates are
manual reflashes.

**Can I output to a TV?**
No. USB-C is USB 2.0 data/audio only. Stream *to* the device instead.

**Is the screen good for GBA?**
It is the reason to buy it: exact 4× integer scaling, 960 × 640, 329 ppi.

**Does Bluetooth audio work?**
Yes, SBC/AAC. No aptX/LDAC.

**Is the fan supposed to be this loud?**
On `max`, yes. Use `auto` or `cool`; Power Save for 2D.

**Can I charge while playing?**
Yes, but heavy 3D + charging heat-soaks the device. Charge between sessions when
you can.

**What happens if I brick it?**
SP Flash Tool restores it. A true hard brick is rare on MT6789; the preloader
BROM mode is available by holding both volume buttons while plugging in.

---

## 13. Appendix: command reference

### adb

| Command | Purpose |
|---|---|
| `adb devices` | list authorized devices |
| `adb shell getprop <prop>` | read a property |
| `adb shell settings get global <key>` | read a setting |
| `adb shell pm list packages` | installed apps |
| `adb shell pm disable-user --user 0 <pkg>` | disable an app |
| `adb shell wm density 240` | larger UI |
| `adb shell wm density reset` | back to 200 |
| `adb shell dumpsys battery` | battery/temperature |
| `adb shell dumpsys batterystats --reset` | start a drain test |
| `adb shell input keyevent 26` | power button |
| `adb pull /sdcard/ROMs` | copy ROMs off |
| `adb push file /sdcard/ROMs/gba/` | copy a ROM on |
| `adb install -r app.apk` | sideload/update an app |
| `adb reboot bootloader` | bootloader |
| `adb reboot fastboot` | userspace fastboot (if supported) |
| `adb exec-out screencap -p > shot.png` | screenshot |

### fastboot

| Command | Purpose |
|---|---|
| `fastboot devices` | list bootloader/fastbootd devices |
| `fastboot getvar unlocked` | lock state |
| `fastboot flashing unlock` | unlock (wipes) |
| `fastboot getvar is-userspace` | `yes` = fastbootd |
| `fastboot reboot fastboot` | enter fastbootd |
| `fastboot flash <partition> <img>` | write |
| `fastboot delete-logical-partition <name>` | remove a logical partition |
| `fastboot -w` | wipe userdata/metadata/cache |
| `fastboot reboot` | reboot |

### Partition map (as used by the flasher)

| Partition | Image | Notes |
|---|---|---|
| `vbmeta_a` | `vbmeta_custom.img` | 8 KB; disables verity/verification |
| `boot_a`, `boot_b` | `boot_custom.img` | kernel + ramdisk, both slots |
| `vendor_boot_a` | `vendor_boot_custom.img` | vendor ramdisk |
| `system` | `system_custom.img` | logical, inside `super`; 3.25 GB |
| `vendor` | `vendor_custom.img` | logical; 933 MB |
| `userdata`, `metadata` | erased | by `EraseUserData.bat` |

### Glossary

- **AVB / vbmeta** — Android Verified Boot; the vbmeta image carries the
  signatures/hashes. GammaOS flashes a custom vbmeta with verification disabled.
- **fastbootd** — userspace fastboot, required to write logical partitions
  (`system`, `vendor`) inside `super`.
- **GSI** — Generic System Image; GammaOS is a LineageOS GSI plus a vendor image.
- **Magisk** — systemless root; modules overlay files at boot.
- **Scoped storage** — Android 11+ file-access rules; GammaOS relaxes them.
- **BROM / preloader** — MediaTek's boot ROM mode, used by SP Flash Tool for
  unbricking.

### How this guide was verified

- Release assets, sizes and the Lite SHA-256 were checked on 2026-11-25.
- The Lite archive was extracted and both `system_custom.img` and
  `vendor_custom.img` were mounted read-only.
- The official `.bat` scripts, init `.rc` files, GammaOS shell scripts, build
  properties, preinstalled APK list and emulator core configs were read directly
  from those images. Quotes in [firmware/NOTES.md](firmware/NOTES.md) are
  verbatim.
- Installation and troubleshooting steps were cross-checked against the upstream
  wiki and issues #34, #37, #38, #54, #110, #144, #191, #199, #327, #349.
- Hardware specs and battery life come from the reviews listed in
  [SOURCES.md](SOURCES.md); they are marked as review data, not firmware facts.
- On 2026-11-26 the whole stack was executed on a retail Pocket Micro
  (GammaOS Next v1 Full): bootloader unlock, full flash, debloat, all emulators
  installed and booted with real content (GBA, GB, SNES, Genesis, NES, PS1,
  PICO-8, PSP, NDS, N64, Dreamcast, GameCube and Wii homebrew), Daijisho
  platforms added and synced, Dolphin pad mapping verified on-screen. Details in
  [evidence/qa.txt](evidence/qa.txt).

If a future release changes any of this, the firmware files win. Re-run the
inspection recipe in [firmware/NOTES.md](firmware/NOTES.md#9-reproduce-this-inspection)
before trusting an old guide.
