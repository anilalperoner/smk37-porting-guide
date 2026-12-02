# Porting an fm1-base firmware to the SMK-37 Pro

**[Türkçe](PORTING.tr.md)** · [README](README.md) · [Checklist](CHECKLIST.md) · [FAQ](FAQ.md)

This is the way two firmwares were brought to the M-VAVE SMK-37 Pro:
[CHOPPAH](https://github.com/anilalperoner/choppah-smk37-pro) (someone else's FM-1 app, ported) and
[YANKI](https://github.com/anilalperoner/yanki-smk37-pro) (a new app written on fm1-base for the SMK). Both run on
a real SMK-37 Pro and go back to the stock V016 cleanly.

The background, the hardware and the update machinery come from genkigenki's
[fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37) port kit. Read its `docs/01-hardware.md`,
`02-update-and-recovery.md` and `08-pitfalls.md` alongside this guide. The kit's step-by-step part
(`03-porting-steps.md`) is written for **SLOOP and Felucca forks**; this guide covers the other family,
**apps built on [fm1-base](https://github.com/charlesvestal/fm1-base)**, which the kit does not.

> Note: fm1-base and felucca-bsp have a `smk37-inhouse` branch upstream. When official SMK support lands there,
> parts of section 3 will be replaced by it. Check before you start.

## Contents

0. [Which family is your firmware?](#0-which-family-is-your-firmware)
1. [Before you start](#1-before-you-start)
2. [Get the source and a baseline](#2-get-the-source-and-a-baseline)
3. [The SMK-37 board layer](#3-the-smk-37-board-layer)
4. [The app layer: map the controls](#4-the-app-layer-map-the-controls)
5. [Build and budgets](#5-build-and-budgets)
6. [Test on a computer](#6-test-on-a-computer)
7. [Test on the keyboard](#7-test-on-the-keyboard)
8. [Recovery](#8-recovery)
9. [Release](#9-release)
10. [Lessons learned](#10-lessons-learned)

## 0. Which family is your firmware?

| You see | Family | Go to |
|---|---|---|
| `base/` (a submodule or clone of `charlesvestal/fm1-base`), `app/` with `fm1.toml`, `build.sh` calling `base/tools/build.py` | **fm1-base** | this guide |
| `firmware/hal/`, `firmware/src/`, `tools/build.py`, history from `isod89/sloop-fm1` | SLOOP | the kit's `03-porting-steps.md`, layer on `genkigenki/sloop-fm1` branch `smk37` |
| `firmware/`, `web/`, history from `hugelton/Felucca` | Felucca | the kit's `03-porting-steps.md`, layer on `genkigenki/Felucca` branch `smk37` |

A copied tree without history: compare `tools/build.py` and the HAL folder with the nearest release by hand.

## 1. Before you start

**Hardware and safety**

- An SMK-37 Pro on **M-VAVE V016** (`SMK-37 Pro_016`).
- **A full flash backup of that unit, made first**: see
  [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup). Two identical 1 MiB dumps, `trimdat` at
  `0xC1224`, kept in two places.
- M-VAVE's `SMK-37 Pro_016.fwsc`, for the way back. It is M-VAVE's file: keep it locally, never in a repository.

**The flash map you must respect**

![SMK-37 Pro flash map](docs/img/flash-map.svg)

| Range | What | Your firmware |
|---|---|---|
| `0x00000–0x03FFF` | boot | **never writes** |
| `0x04000–0x9CFFF` | app area (slot `0x97400` = 619 520 B) | written by the update loader only |
| `0x9D000–0xBAFFF` | store: settings, projects (the stock firmware's VM) | the app's data |
| `0xBB000–0xBFFFF` | update staging; update record at `0xBFF00` | the update path |
| `0xC0000–0xC1FFF` | Bluetooth pairing + factory calibration | **never writes** |
| `0xC2000–0xE9FFF` | USRFLASH (user samples in the reference ports) | optional data |
| `0xF4000–0xFDFFF` | stock resources (USR) | **never writes** |
| `0xFF000–0xFFFFF` | key_mac, unit-unique | **never writes** |

The board layer enforces this twice (the app's flash code and the loader refuse those addresses) and the tests
check it. Do not weaken it.

**Computer**

- Linux x86-64 (or WSL2). The JieLi toolchain is Linux only. On Windows clone with
  `git clone -c core.autocrlf=false ...`, or patches stop applying.
- `git`, `python3`, a host C compiler; Python packages `mido python-rtmidi` (installer) in a venv.
- The JieLi pi32v2 toolchain, in `~/.jieli/toolchain`:
  `curl -fL https://pkgman.jieliapp.com/s/linux-toolchain | tar -xJ -C ~/.jieli`, then link the
  `jieli-linux-toolchains-*` folder to `~/.jieli/toolchain`. `JIELI_TOOLCHAIN` must name the folder that contains
  `pi32v2/`.
- Three files of JieLi's AC79 SDK (tag `AC79NN_SDK_V1.2.1_2023-12-13`, folder `cpu/wl82/tools`):
  `uboot.boot`, `cfg_tool.bin`, `cfg/eq_cfg_hw.bin`, in `~/fw-AC79_AIoT_SDK/cpu/wl82/tools` (`AC79_SDK` overrides).
  gitee drops connections now and then: retry. YANKI's
  [`scripts/bootstrap.sh`](https://github.com/anilalperoner/yanki-smk37-pro/blob/main/scripts/bootstrap.sh) does
  all of this, with the files' SHA-256, and can be copied.

## 2. Get the source and a baseline

Pin every upstream at a commit. The layer in this guide is tested on:

| Project | Commit | Folder in the app |
|---|---|---|
| [fm1-base](https://github.com/charlesvestal/fm1-base) | `c8e0599` | `base/` |
| [felucca-bsp](https://github.com/hugelton/felucca-bsp) | `18eadad` | `base/bsp/` |
| your app (CHOPPAH: [fm1-break-choppah](https://github.com/profikid/fm1-break-choppah)) | e.g. `8068c7a` | the repository root, `app/` |

```sh
git clone https://github.com/<author>/<app>.git && cd <app>
git checkout -b smk37 <app-commit>
git submodule update --init --recursive
git -C base log -1 --oneline       # which fm1-base the app uses
```

If the app uses another fm1-base commit than `c8e0599`, either move `base/` to `c8e0599` (if the app builds there)
or apply the layer with `git am -3` and resolve the conflicts (section 3).

**Baseline.** Build the FM-1 package unchanged and keep its hashes. Everything SMK must sit behind `BOARD=smk37`,
and the FM-1 build must stay byte-identical:

```sh
./build.sh
sha256sum app/build/*.fwsc app/build/*.bin > ../fm1-reference.sha256
```

Builds embed `__DATE__`, so compare on the same day (or rebuild the baseline that day:
`git worktree add ../baseline <app-commit>`).

## 3. The SMK-37 board layer

![The layers of a port](docs/img/layers.svg)

The layer is two patch series, one for felucca-bsp and one for fm1-base. The newest copy is in YANKI's
[`patches/`](https://github.com/anilalperoner/yanki-smk37-pro/tree/main/patches): CHOPPAH beta 1's layer plus the
pad release and the pitch-wheel fixes.

**felucca-bsp** (`base/bsp`)

| Patch | What |
|---|---|
| `0001` boards/smk37 | the input HAL under the FM-1's names (`fm1_input.h`: 37 velocity keys with the factory calibration, 18 buttons + LEDs, 8 encoders, 16 pads, 4 faders, 2 wheels, battery via the muxed ADC), LCD pins and init (`fm1_lcd_hw.h`), pad LEDs (WS2812 on SPI1 group B), `smk_board.h` (flash map, protected ranges with a second guard, write windows); `chip/ota.c` stages at `0xBB000` with the stock record name and refuses an FM-1 package on the SMK; the loader writes `0x4000–0x9CFFF` and clears the VM's records only |
| `0002` pad release | a pad settles a little above its base after a hit: release by the peak too |

**fm1-base** (`base`)

| Patch | What |
|---|---|
| `0001` SMK-37 target | `tools/build.py`: `BOARD=smk37`, `MODEL=pro\|elite\|mke`, the `0x97400` slot (a per-board copy of the linker script), identity `SMK-37 Pro_9XY`, output `NAME-smk37.fwsc`; `fm1pkg_make.py`: the SMK region table (as the stock V016 package's); `device/`: flash policy (store and staging only), JEDEC `0xEB6014`, no TRS MIDI IN (its pin is a matrix row), the panel map by the SMK's buttons, K1 as the app's MASTER, the `plat_smk_*` API (`include/plat.h`); `host/plat_host.c`: the simulator gets the SMK's controls; `fm1_install.py`: the 36-block stock package, SMK port names, the model checked on every path; tests `tests/smk37_*` |
| `0002` | SCALE labels, FX-library pad knobs, a wider pitch-wheel rest band, classic install on the SMK |
| `0003` | moves the `bsp` pointer only: leave it out when applying with `--exclude=bsp` |
| `0004`–`0007` | the pitch wheel: the centre follows slowly, recentred after 250 ms still, drift by time not per call, taught on GLOBAL + KNOB BANK |
| `0008` | `firmware.json` names the SMK model and its flash parts |

Apply (from the app's root):

```sh
P=/path/to/yanki-smk37-pro/patches
(cd base/bsp && git checkout -b smk37 18eadad && git am -3 $P/felucca-bsp/*.patch)
(cd base     && git checkout -b smk37 c8e0599 && for p in $P/fm1-base/*.patch; do git am -3 --exclude=bsp "$p"; done)
```

(`git apply` instead of `git am` if you do not want commits, as YANKI's bootstrap does.) Then:

```sh
./build.sh && sha256sum -c ../fm1-reference.sha256     # FM-1 unchanged
BOARD=smk37 ./build.sh                                  # the SMK package compiles and links
```

At this point the app already runs on the SMK in the FM-1's shape: the middle 27 keys (F3–G5) are the FM-1's keys,
K2–K8 its knobs, the buttons by printed name. The rest of the keyboard does nothing yet.

### The API the layer adds (`include/plat.h`, under `#if BOARD_SMK37`)

The FM-1 calls keep their meaning: `plat_keys` = keybed keys 5..31, `plat_buttons` = the 14 FM-1 buttons by the panel
map, `plat_enc(EN_*)` = K2..K8. The SMK's extras:

| Call | Gives |
|---|---|
| `plat_smk_buttons()`, `plat_smk_button_edges(&released)` | all 18 buttons (`PLAT_SMK_KNOB_BANK` ... `PLAT_SMK_REC`), held / pressed since last call |
| `plat_smk_keys(&lo,&hi)`, `plat_smk_key_edges(&lo,&hi)`, `plat_key_vel(k)` | all 37 keys (0 = C3 .. 36 = C6), velocity 1..127 |
| `plat_smk_pads()`, `plat_smk_pad_edges()`, `plat_smk_pad_vel(p)`, `plat_smk_pad_pressure(p)` | 16 pads (0..7 top row, 8..15 bottom), velocity, pressure while held |
| `plat_smk_fader(f)` | faders 0..3: 0..127, -1 until read |
| `plat_smk_bend()`, `plat_smk_mod()` | pitch wheel -8192..8191 (self-calibrating), mod wheel 0..127 |
| `plat_smk_enc(k)` | K1..K8 as 0..7: detents since last call. K2..K8 are shared with `plat_enc`: whoever reads first gets the turn |
| `plat_smk_leds(bits)`, `plat_smk_pad_rgb(p, 0xRRGGBB)` | button LEDs (+ `PLAT_SMK_LED_PLAY_RED`), pad colours (sent once a frame when changed) |
| `plat_master_set(q12)` | MASTER 0..4096: K1 has no pot, the app reads `plat_smk_enc(0)` and sets this |

`PLAT_DATA_OK` is always false on the SMK (`0x97000..` is app area there): no FM-1 data windows.

## 4. The app layer: map the controls

**Starting a new firmware rather than porting one?** Copy [hello-smk37](https://github.com/anilalperoner/hello-smk37):
the board layer, the build, the tests and an app that reads every control, ready. Its `app/app.c` is also the
shortest working example of every call below.

Put the SMK code in **one file** (CHOPPAH: `app/ui/smk.c`, 476 lines) behind `#if BOARD_SMK37`, and call into it from
a few places in the app (input poll, draw, save). Do not spread `BOARD_SMK37` through the app.

Start from the FM-1 behaviour (the app's manual still applies), then add the SMK's controls:

| SMK-37 | Typical use | Notes |
|---|---|---|
| K1 | MASTER | No pot: read `plat_smk_enc(0)`, keep your own position, call `plat_master_set`. Show it in dB; fine steps on a slow turn, coarse on a fast one (the knob is an endless encoder, no detents felt). Clamp the position at the cap, or turning down does nothing for many steps. |
| K5–K8 | the FM-1's K1–K4 | On-screen "K1".."K4" from the FM-1 must become K5..K8 on the SMK (macro + string concatenation, FM-1 text unchanged). |
| KNOB BANK | a second bank on K5–K8 | CHOPPAH: PAN / DENSITY / MATH / CHAOS. YANKI: 3 banks (synth + 2 × 8 effects). |
| 4 faders, FADER BANK | levels, filter, sends | **Soft takeover**: a fader takes over only once it passes the stored value. |
| 16 pads | performance, effects | Velocity = amount. SCALE + pad = latch is a good convention. A pad must end what it started even if the layout changed while held: keep per-pad state. |
| outer keys C3–E3, G#5–C6 | extra notes / drums | `plat_smk_key_edges` gives all 37. |
| pitch / mod wheel | bend, filter or LFO | the layer calibrates; add a calibration page if the app is pitch-critical. |
| button / pad LEDs | state | send pad colours only on change. |

**Stored data.** Keep the app's store inside `0x9D000–0xBAFFF` (the layer maps it). When you add a field to the
settings struct, **append** it: older records load short and the new fields keep their defaults. Check the
record's length and version on load, so another firmware's leftovers are not read as yours.

**Identity.** The package identity is `SMK-37 Pro_9XY`; with fm1-base, `--release X.Y` gives `9XY` (YANKI 0.6 =
`SMK-37 Pro_906`). Dev builds are `_900`. The installer's `--info` shows it, so testers can tell versions apart.

## 5. Build and budgets

```sh
BOARD=smk37 ./build.sh                    # app/build/<app>-smk37.fwsc  (MODEL=elite|mke: untested here)
cp app/build/<app>-smk37.fwsc ../         # both boards share build/ intermediates: keep the SMK package
./build.sh && sha256sum -c ../fm1-reference.sha256
```

| Budget | Limit | CHOPPAH beta 1 |
|---|---|---|
| app image | 619 520 B (`0x97400`) | ~559 KB |
| static RAM | 98 304 B | ~96.5 KB (**tight**) |
| pool | ~344 KB | ~317 KB |
| package | | 656 KB |

The layer costs about 1.8 KB of flash and 1.2 KB of RAM over the FM-1 build. Big buffers (a delay line) go in
the pool, not in static RAM. If something does not fit, say so and choose; do not silently drop a feature.

Builds are reproducible on the same source and day: CHOPPAH's `apply.sh` rebuilds the release package bit for bit,
and YANKI has a CI job that does it from a tag.

## 6. Test on a computer

- **Host simulator:** `BOARD=smk37 ./build.sh --host` builds the app on a simulated SMK. A scenario file
  (`tests/scenarios/smk37.txt`) presses keys, pads, faders and knobs, checks values, and `shot file.png` saves a
  240×240 screen (good for README and hub images).
- **The layer's tests** (`base/tests/smk37_*`):
  `smk37_flash_test` (every write path refuses the protected ranges), `smk37_ota_test` (staging at `0xBB000`; an
  FM-1 package refused; with `STOCK=` M-VAVE's V016 accepted), `smk37_ldr_test` (the loader on a real flash image:
  with `DUMP=your-backup.bin` only the app area changes, everything else byte for byte), `smk37_install_test`
  (the model checked on every installer path).
- **DSP alone:** keep the engine plain C without platform calls (YANKI: `app/dsp/`), render it to WAV on the
  computer and listen before it ever touches the keyboard.

`DUMP`, `STOCK` and any FM-1 package are your own files: pass them as variables, never commit them.

## 7. Test on the keyboard

Install with the layer's installer (`base/tools/fm1_install.py`, needs `mido python-rtmidi`):

```sh
sha256sum <app>-smk37.fwsc
python3 fm1_install.py <app>-smk37.fwsc        # answer y; 1–2 minutes, do not unplug
python3 fm1_install.py --info                  # SMK-37 Pro_9XY [running]
```

- The **fast install hangs at 3 % on the SMK** ("USB LOST"); the layer's installer uses the classic, whole-package
  install on SMK models by itself (`--classic` with an older one).
- Start from V016. Coming from another custom firmware: go back to V016 first.
- The first boot clears data that is not the firmware's own (the stock settings). Calibration and Bluetooth are
  untouched.

Go through the [checklist](CHECKLIST.md): every key with soft and hard strokes, pads, faders end to end, wheels,
every knob, every button, LEDs, audio, USB MIDI, settings across a power cycle, then **back to V016 and back again**
with the same installer, and `--info` each time.

## 8. Recovery

| Situation | What to do |
|---|---|
| Install interrupted | Power-cycle and run the same install again: the loader resumes. |
| Back to stock | `python3 fm1_install.py "SMK-37 Pro_016.fwsc"` |
| Crash at boot | fm1-base counts failed boots and opens a safe/recovery mode with USB on; install V016 from there. |
| Need the chip's boot mode | fm1-base layer: REC held at power-on (`enter_uboot`); OCTAVE- + OCTAVE+ at power-on is the button setup, not boot mode. Then `jl-uboot-tool` as in [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup). |
| Nothing answers on USB | The mask ROM enters UBOOT by itself when the boot area is broken; otherwise a JieLi USB_KEY dongle (built for the FM-1, untried on the SMK). |

Never write `0x0–0x3FFF`, `0xC0000–0xC1FFF` or `0xFF000–` except from **your own** dump, and only if damaged.

## 9. Release

- **Name and credit.** A port keeps the original project's name, logo and boot screen; credit the author first.
  Your own firmware gets your own name and maker name.
- **Source.** Ship the source: either a repository, or patch series on the pinned upstream commits plus an
  `apply.sh` that clones and applies them (CHOPPAH). State the commits.
- **Licences** follow the files you change: fm1-base is MPL-2.0, felucca-bsp is licensed per file (see its
  headers), the app keeps its own. Code taken from Skiff makes that part GPL-3.0.
- **Never ship** M-VAVE's firmware, images, manuals or anyone's flash dump. `.gitignore` `*.bin`.
- **Package:** attach `<app>-smk37.fwsc` and its SHA-256 to a GitHub release; mark it beta and say how many units
  it was tested on.
- **README:** what it is, "make a full backup first", "start from V016", install, what it writes and never writes,
  the way back, the tested round trip, known issues, how to report.
- **[The Firmware Hub](https://thefirmwarehub.com/submit/):** wants a firmware tested on a real unit (from V016 and
  back), its own name and maker (not another maker's), sounds you may share (`"sounds": "own"` for synthesized
  ones; no samples from records), an open licence and a `fmhub.json`.
- An upstream pull request to the original app is the best end, when its author wants it.

## 10. Lessons learned

- **Pitch wheel:** track the centre **by time** (at most one step per 250 ms), not per loop call; the loop runs
  thousands of times a second and a slow push drags the centre, leaving bend on after release. Dead band ±12.
- **Pads** can settle above their base after a hit: detect the release against the peak too, and close hits that
  were pressed and released between two scans.
- **The LCD and the pad LEDs share SPI1**: flush LED data only between LCD transfers, or colours go wrong.
- **RAM is the tightest budget.** Measure static RAM on every build.
- **Fast install does not work on the SMK**; classic install does.
- **Encoders:** one step per detent; K1 has no stops.
- **Timing:** the SMK's input scan does not run at the FM-1's rate: anything counted in scan frames (debounce,
  hold times) must be counted in time instead.
- **Button loops** over `14u` miss FX, SEQ, PLAY and REC (ids 14..17): use the board's count.
- **Header changes** are sometimes missed by the build: touch the files that include them, rebuild, compare hashes.
- **Copying packages to the install folder:** check the SHA-256 after every copy; once an old copy was installed.
- **Talk changes through first**, build when agreed; write down every control in a control table (`SMK37.md` /
  `CONTROLS`) and keep it in step with the scenario file.
