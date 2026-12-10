# Pocket Micro → GammaOS **Full** — the simple version

Windows PC. One folder. Four steps. Recovery is built in.

> Linux/macOS: use `scripts/flash-linux.sh` from the parent folder; the easy
> bundle is Windows-only.

> Put the `easy` folder on the PC (e.g. `C:\PocketMicro`). Everything below is
> double-clicking numbered items in `START-HERE.bat`. The only typing is `YES`,
> and the only button you press on the Micro is **Volume Up** once.
>
> In a hurry: `START-HERE.bat` → **[A] FULL AUTO** does prepare → flash → wait →
> tune. It still asks `YES`, Volume Up, and (after boot) Enter once.

---

## 1. Prepare (once)

Double-click **`easy\START-HERE.bat`** → **`[1] Prepare`**.

It downloads and verifies:

- Android platform-tools **35.0.1** (the fastboot that works)
- the **Full** GammaOS image (2.0 GB)
- the **AYANEO stock recovery** package (1.8 GB)
- 7-Zip standalone

and extracts them. About **4 GB / 10–20 minutes**, once.

When it says **READY**, continue.

---

## 2. Put the Micro in the right state (once)

On the Micro:

1. Settings → About phone → tap **Build number** 7 times.
2. Settings → System → **Developer options**:
   - **USB debugging** → ON
   - **OEM unlocking** → ON
3. Set the controller layout to **Xbox** (some builds call it **English layout**).
4. Reboot once into stock.

Plug the Micro into the PC with a **data** USB-C cable (rear USB 2.0 port, no
hub). Accept **Allow USB debugging** and tick **Always allow**.

---

## 3. Flash Full

If the Micro has saves you care about, run **`[5] Back up saves`** first.

**`START-HERE.bat`** → **`[2] Flash Full`**.

- Type `YES`.
- When it says **PRESS VOLUME UP**, press **Volume Up** on the Micro.
- Wait about **10 minutes**. Do not unplug.

It unlocks (if needed), flashes vbmeta/boot/vendor_boot/system/vendor, wipes
userdata, and reboots.

First boot: **5–10 minutes**. Finish the wizard (Wi-Fi, analog calibration).
Full asks for **one reboot** — do it.

---

## 4. Tune

The wipe turned USB debugging off. Turn it back on:

Settings → About phone → tap **Build number** 7× → Developer options →
**USB debugging** ON → accept the prompt on the PC.

Then **`START-HERE.bat`** → **`[3] Tune`**.

On the device, set the Quick Settings tiles:

| Tile | Set to |
|---|---|
| Fan | **auto** (or cool for 3D in a quiet room) |
| Performance | **Power Save** for GBA/SNES/PS1; **Normal** for PSP/DS/N64/Dreamcast |
| Deep sleep | **ON** |
| USB controller | **OFF** only when you need file transfer |

BIOS → `/sdcard/RetroArch/system`
ROMs → `/sdcard/ROMs/<system>`

Everything that needs a BIOS also has a one-click installer: drop the files you
dumped from your own consoles into `BIOS\` next to `START-HERE.bat`, then run
**`[7] BIOS`**. It puts each file where DuckStation, NetherSX2, RetroArch,
Flycast and Azahar look for it and verifies the copy. PS1 already plays through
RetroArch without any BIOS; PS2, Saturn and 3DS need their files.

Done.

---

## Recovery (built in)

### Bootloop / black screen / "it won't boot"

**`START-HERE.bat`** → **`[6] Recover`**

1. **Reflash GammaOS, keep data** — fixes a bad flash
2. **Wipe data only** — fixes a bad first boot
3. **Show hardware fastboot combo** — if the PC can't see it
4. **Restore stock** — same as below

### Back to AYANEO stock Android

**`START-HERE.bat`** → **`[0] Restore stock`** → choose **1 (Automatic)**.

1. Power the Micro **fully off**.
2. Press **Enter** in the window, then plug in USB-C **immediately**.
3. SP Flash Tool console mode scans for 2 minutes and flashes automatically.
4. If it does not reboot, hold **Power ~10 s** and turn it on.

If automatic fails, install the MediaTek USB VCOM driver, or right-click
`9-RESTORE-STOCK.bat` → **Run as administrator**. Then run it again and choose
**2 (GUI)**:

1. Click **Choose** (some builds: **Download-XML** folder icon) → **Ctrl+V** → Open.
2. Action: **Download**. Leave **`userdata` checked** for a clean stock restore.
3. Power the Micro **fully off**.
4. Click **Download first**, then plug in USB-C.
5. Wait for the green check. It boots stock.

This wipes the device and returns it to AYANEO Android 13. The bootloader stays
unlocked (fine; relock only if you know why).

---

## If it complains

| Message | Fix |
|---|---|
| `No device` | data cable, rear USB 2.0, no hub; revoke USB authorizations, replug, accept. Some units only show adb with the **screen off** — let it sleep, retry. |
| `Failed to find AVB_MAGIC` | fastboot 36 on the PC. Delete `easy\tools\platform-tools`, run **[1]** again. |
| Step 5 stuck / `Failed to boot into userspace fastboot` | Device should show red **fastbootd**. Install the Google USB driver for that interface (Device Manager → Android Bootloader Interface), run **[2]** again. |
| `Prohibit unlock operation` | OEM unlocking was off. Enable it, boot stock once, run **[2]** again. |
| `No adb device` after first boot | The wipe disabled USB debugging. Enable it again (step 4). |

Full details, emulator settings and the "why": [GUIDE.md](GUIDE.md),
[TUNING.md](TUNING.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
