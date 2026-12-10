# Pocket Micro + GammaOS Next — tuning reference

All values here were read from the v1.0.0 image itself (`/vendor/bin/setclock_*.sh`,
`/vendor/bin/setfan_*.sh`, `/vendor/etc/init/init.gammaos_*.rc`,
`/system/build.prop`, `/vendor/build.prop`, `/system/bin/setup.sh`).
See [firmware/NOTES.md](firmware/NOTES.md) for the extraction evidence.

---

## 1. Performance modes (`persist.gammaos.performance_mode`)

GammaOS calls them **Max**, **Normal** and **Power Save**; internally the values
are `max`, `stock` and `powersave`. Cycle them from the **Performance** Quick
Settings tile.

| | CPU little (A55 ×6) | CPU big (A76 ×2) | GPU (Mali-G57 MC2) | Memory (DVFSRC) |
|---|---|---|---|---|
| **Max** | 2.0 GHz fixed, `performance` | 2.2 GHz fixed, `performance` | **1.1 GHz fixed**, `performance` | 4266 MHz fixed, `performance` |
| **Normal** (`stock`) | 0.5–2.0 GHz, `sugov_ext` | 0.725–2.2 GHz, `sugov_ext` | **1.1 GHz fixed**, `performance` | 0.8–4.266 GHz, `userspace` |
| **Power Save** | 0.5–1.0 GHz, `sugov_ext` | 0.725 GHz fixed, `powersave` | **390 MHz fixed**, `powersave` | 800 MHz fixed, `powersave` |

**The important discovery:** *Normal is not a low-power mode.* The GPU is pinned
at its maximum 1.1 GHz in both Max and Normal. Only Power Save actually lowers
the GPU. Consequences:

- 2D systems (GB/GBC/GBA/NES/SNES/Genesis/PS1) run perfectly in **Power Save**
  and use far less battery and generate far less heat.
- PSP/DS/N64/Saturn/Dreamcast: start in **Normal**; drop to Power Save only if
  the frame rate holds.
- GameCube/Wii/PS2/3DS: **Max** helps the big cores, but the GPU is already at
  maximum in Normal, so the gain is smaller than the label suggests.
- Because the GPU is pinned at 1.1 GHz, the device runs warmer than it needs to
  in Normal. Expect the fan to cycle in 3D games even when CPU load is low.

> Verified in `setclock_stock.sh`: `min_freq = max_freq = 1100000000` and
> `governor = performance` for `13000000.mali`. `setclock_max.sh` is identical
> for the GPU; it only differs on CPU/DVFSRC.

### Manually checking what is active

```sh
adb shell 'cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq;
           cat /sys/devices/system/cpu/cpufreq/policy6/scaling_cur_freq;
           cat /sys/devices/platform/soc/13000000.mali/devfreq/13000000.mali/cur_freq;
           getprop persist.gammaos.performance_mode'
```

Frequencies are in kHz (GPU in Hz).

---

## 2. Fan modes (`persist.gammaos.fan_mode`)

The fan is controlled by a single duty value,
`/sys/devices/platform/soc/soc:odm/soc:odm:yt_fan/yt_fan_start`.

| Mode | Value written | Effect |
|---|---|---|
| `off` | `0` | fan stopped |
| `cool` | `40` | ~40 % duty, quiet |
| `max` | `99` | ~99 % duty, loud but coolest |
| `auto` | dynamic | `off` below 50 °C CPU / 45 °C GPU, `cool` above, `max` above 60 °C CPU / 55 °C GPU; polled every 5 s |

Auto mode writes its decision to `persist.gammaos.fan_mode_auto`, and init starts
the matching service. When the screen turns off, the fan is forced off.

Recommended:

- 8/16-bit and PS1 in Power Save: **off** or **auto** (the device stays cool).
- PSP/DS/N64: **auto**.
- GameCube/Wii/PS2, or charging while playing: **cool** or **max**.
- In a quiet room: **cool** is the sweet spot; `max` is genuinely loud.

The fan intake/exhaust is on the back/top of the shell — never play on a bed or
blanket.

---

## 3. Sleep, standby and battery

Verified mechanisms:

- **`enforcesleep`** (always started at boot) runs every 5 s; when the screen is
  asleep and the charger is unplugged it writes `mem` to `/sys/power/state`
  (suspend-to-RAM) and logs to `/sdcard/sleep.txt`.
- **Deep Sleep / ultra-low-power** (`persist.gammaos.ultra_low_power_saving_mode=1`)
  additionally takes CPUs 1–7 offline, turns the LED off, disables the joypad
  and suspends. This is the **Deep sleep** Quick Settings tile.
- **zRAM** is enabled at boot (`swapon /dev/block/zram0`), plus a swap partition
  if present.
- **`drop_caches`** is an unconditional boot service: after provisioning it runs
  `echo 3 > /proc/sys/vm/drop_caches` every 15 s, forever. It keeps free RAM high
  but throws away page cache. `persist.sys.enable_mem_clear` does **not** control
  this loop; it only gates the separate `mem_clear`/memallocator service. If you
  want to test life without the loop, stop the service until reboot with
  `su -c 'setprop ctl.stop drop_caches'` and compare app-switch speed and
  battery.

Battery reality (2600 mAh): roughly **3 h** of 3D emulation at high brightness,
**5–6 h** mixed, **6–8 h** of GBA in Power Save. Charging is slow relative to
modern phones; charge while powered off for the fastest fill.

Standby test (do this once, after setup):

```sh
adb shell dumpsys batterystats --reset
# lock the device, leave it 8 hours, then:
adb shell dumpsys batterystats | head -40
adb shell 'cat /sys/class/power_supply/battery/capacity'
```

Below ~1 %/hour is good. If it is worse, check that Wi-Fi is off during sleep,
Bluetooth is off, and that Deep sleep is enabled.

---

## 4. Display

- Panel: 3.5" IPS, **960 × 640**, 60 Hz, 329 ppi, touch.
- Density: `ro.sf.lcd_density=200` → a 768 × 512 dp desktop. If text is too
  small for you, `adb shell wm density 240` gives a 640 × 427 dp desktop; undo
  with `wm density reset`.
- **DC dimming** (`persist.gammaos.dcdimmingemulation`) is implemented as
  Android's *reduce bright colors* / extra-dim. It lowers brightness and PWM
  perception but also washes out colour; use it at night, not for colour-critical
  games.
- Keep **auto-rotate off** and landscape locked. GammaOS's rotation controls
  enforce landscape for apps that misbehave.
- No video out: the USB-C port is USB 2.0 data/audio only. There is no HDMI alt
  mode and no DisplayPort. Do not buy a dock expecting TV output.

---

## 5. Input

| Setting | Property | Values |
|---|---|---|
| ABXY swap | `persist.gammaos.abxyswap` | `on` / `off` |
| D-pad ↔ left stick | `persist.gammaos.dpadanalogswap` | `on` / `off` |
| Left stick invert | `persist.gammaos.leftstickinvert` | `on` / `off` |
| Right stick invert | `persist.gammaos.rightstickinvert` | `on` / `off` |
| Sensitivity | `persist.gammaos.analogsensitivity` | `-3` (50 %) … `0` (100 %) … `3` (150 %) |
| Deadzone | `persist.gammaos.analogdeadzone` | `0` (0 %) … `4` (20 %) |

All of these have Quick Settings tiles. Calibration lives in the bundled
**GammaAnalog** app (`com.gamma.analogcalibrator`) and in the first-boot wizard;
run it if a stick drifts or does not reach the edges.

Physical face buttons are exposed as a **virtual Xbox 360 pad** by `gammapad`.
The two bottom "extra" buttons and the AYA button are mapped in
`/data/GammaPad/MAPPINGS` to Android `BACK`, `ALL_APPLICATIONS` (recents) and
`MENU`. The **Mapping editor** Quick Settings tile edits that file, so they can
be turned into real gamepad buttons if an emulator needs them.

Known quirk: some units register double presses (upstream issue #349, open).
Test with any gamepad tester; if it happens, a reflash or a different unit is the
only known cure today.

---

## 6. USB, ADB and file transfer

`gammapad` owns the USB controller by default. To get MTP/file transfer, turn
**off** the **USB controller** (Joypad) Quick Settings tile, or:

```sh
adb shell setprop persist.gammaos.usbcontrollerswitch off
```

Turn it back on for the built-in gamepad. For bulk ROM copies, a microSD card
reader in the PC is faster and more reliable than MTP (USB 2.0).

ADB over Wi-Fi is preconfigured on port 5555 in the vendor props. Treat any
"always allow" authorization as permanent; revoke USB debugging authorizations
when you are done setting up.

---

## 7. Per-system emulator reference

What ships in the image (installed on first boot by `LineageSetupWizard` →
`/system/bin/setup.sh`):

| App | Version | Package |
|---|---|---|
| RetroArch (64-bit) | bundled aarch64 build + 152 cores | `com.retroarch.aarch64` |
| Daijisho | 4.12 | `com.magneticchen.daijishou` |
| PPSSPP | 1.18.1 | `org.ppsspp.ppsspp` |
| DraStic | r2.6.0.4a | `com.dsemu.drastic` |
| Flycast | release build | `com.flycast.emulator` |
| M64Plus FZ | 3.0.335 | `org.mupen64plusae.v3.fzurita` |
| Aurora Store | 4.6.2 | `com.aurora.store` |
| MiXplorer | 6.64.3 | file manager |
| Firefox | 139.0 | browser |
| Magisk | 27.0 | root |
| GammaAnalog | — | stick calibration |

Recommended starting points. "Expected" is for a stock-clocked Helio G99 at
60 Hz, 1×–2× resolution; measure with RetroArch's FPS overlay or PPSSPP's
stats, and tune from there.

| System | Use | Key settings | Expected |
|---|---|---|---|
| GB / GBC | RetroArch **Gambatte** | `gb_colorization=internal`, TWB64 palette, integer 4× | perfect |
| GBA | RetroArch **mGBA** | integer 4× (exactly 960×640), `mgba_color_correction=OFF` for brightness or `ON` for accuracy, `use_bios=ON` | perfect |
| NES | RetroArch **Nestopia** or **Mesen** | default palette `cxa2025as`; 2× integer | perfect |
| SNES | RetroArch **Snes9x** | 4:3, 2× integer (640×480) or sharp-bilinear to 2.66×; SuperFX overclock only for Star Fox | perfect |
| Genesis / SMS / GG | **Genesis Plus GX** | 4:3, 2× integer | perfect |
| Arcade (CPS1/2/3, Neo Geo) | **FBNeo** | 2× integer; `fbneo` hiscore/cheat in `/sdcard/RetroArch/system` | perfect |
| PS1 | **SwanStation** (preconfigured) or DuckStation | BIOS required; 2× (640×480) or 3× (960×720, slightly scaled); PGXP on; 4:3 | perfect at 2×–3× |
| NDS | **DraStic** (fastest) or melonDS | 2× per screen, hybrid layout; DraStic needs its own BIOS/firmware | full speed |
| N64 | **M64Plus FZ** | GLideN64, 2×, frame buffer emulation per game | good; hard titles dip |
| Saturn | **Yaba Sanshiro 2** (install) | 1×, frame skip 1 for hard titles | playable, not all games |
| Dreamcast | **Flycast** | Vulkan or GL, 1×–1.5×, per-pixel alpha | very good |
| PSP | **PPSSPP** | Vulkan, 2× = 960×544 (nearly fills the panel), buffered rendering | very good |
| GameCube | Dolphin (install) | Vulkan, 1×, skip EFB access, compile shaders first | playable on many |
| Wii | Dolphin | 1×, skip EFB, disable EFB copies to RAM | limited |
| PS2 | NetherSX2 (install) | Vulkan, 1×, EE 75 %, MTVU on, unsynchronized readbacks | easy titles only |
| 3DS | Azahar/Lime3DS (install) | 1×, async shaders | experimental |
| Switch / Vita / Wii U | — | — | not viable |

### Scaling math for a 960 × 640 panel

- GBA 240 × 160 → **4× exactly** (960 × 640). Use integer scale, aspect 1:1.
- 4:3 320 × 240 → 2× = 640 × 480 (pillarboxed); 2.66× fills the height
  (853 × 640), 3× fills the width but crops height. Prefer 2× + a sharp-bilinear
  shader if you hate shimmer.
- PSP 480 × 272 → **2× exactly** (960 × 544), small top/bottom bars.
- NDS 256 × 192 → 2× per screen = 512 × 384; stack or side-by-side.
- PS1 320 × 240 → 2× (640×480) or 3× (960×720 → downscaled to 640 height).

### BIOS files (you must supply your own)

| System | Files | Where |
|---|---|---|
| PS1 | `scph5500.bin`, `scph5501.bin`, `scph5502.bin` | `/sdcard/RetroArch/system/` |
| Saturn | `sega_101.bin`, `mpr-17933.bin` | `/sdcard/RetroArch/system/` |
| Dreamcast | `dc_boot.bin`, `dc_flash.bin` | `/sdcard/RetroArch/system/dc/` |
| NDS | `bios7.bin`, `bios9.bin`, `firmware.bin` | DraStic/melonDS folders |
| PS2 | `scph70012.bin` etc. | NetherSX2 folder |

The image ships PPSSPP fonts, FBNeo/MAME hiscore data and sample homebrew ROMs
in `/sdcard/ROMs`, but **no copyrighted BIOS or ROMs**.

---

## 8. GammaOS properties you may want

Set with `adb shell setprop` (root) or a Magisk `service.sh`; most are persisted.

| Property | Default | Meaning |
|---|---|---|
| `persist.gammaos.performance_mode` | unset | `max`, `stock`, `powersave` |
| `persist.gammaos.fan_mode` | unset | `off`, `cool`, `max`, `auto` |
| `persist.gammaos.fan_mode_auto` | — | written by the auto loop |
| `persist.gammaos.ultra_low_power_saving_mode` | unset | `1` enables Deep Sleep |
| `persist.gammaos.usbcontrollerswitch` | `on` | gamepad vs MTP |
| `persist.gammaos.dcdimmingemulation` | unset | `1` = extra dim |
| `persist.gammaos.abxyswap` | `off` | ABXY layout |
| `persist.gammaos.analogsensitivity` | `0` | `-3`…`3` |
| `persist.gammaos.analogdeadzone` | `0` | `0`…`4` |
| `persist.sys.disable_32bit_mode` | `1` | 64-bit-only zygote; set `0` + `setprop sys.gamma_tweak_update 1` to allow 32-bit apps |
| `persist.sys.enable_mem_clear` | `1` | gates the `mem_clear`/memallocator service (not the 15 s drop_caches loop) |
| `persist.sys.disable_webview` | `0` | disable WebView to free RAM (breaks in-app browsers) |

The 32-bit toggle rewrites `/vendor/build.prop` from `build64.prop` or
`build64_32.prop` and needs a reboot. Only do it if a 32-bit-only APK refuses to
install.
