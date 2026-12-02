# FAQ and troubleshooting

**[Türkçe](FAQ.tr.md)** · [Guide](PORTING.md) · [Checklist](CHECKLIST.md)

Problems met while porting CHOPPAH and writing YANKI and hello-smk37, and what fixed them.

## Building

| You see | Cause and fix |
|---|---|
| `no toolchain` | `JIELI_TOOLCHAIN` must name the folder that **contains** `pi32v2/`, not a folder above it. Default `~/.jieli/toolchain` (a link to `jieli-linux-toolchains-*`). |
| The bootstrap stops fetching from gitee | gitee drops connections now and then: run it again (it skips what is done). Or clone the SDK at tag `AC79NN_SDK_V1.2.1_2023-12-13` sparsely (`cpu/wl82/tools`). |
| `FileNotFoundError: .../fw-AC79_AIoT_SDK/include_lib` | That is an FM-1 build of fm1-base's template, which needs the whole SDK. The SMK builds in this guide need only the three files. |
| Patches do not apply on Windows | Git turned LF into CRLF: clone with `git clone -c core.autocrlf=false ...`, build in WSL, not Git Bash. |
| The FM-1 build is no longer byte-identical | Something SMK is outside `#if BOARD_SMK37`, a new compiler flag reached the FM-1 path, or the baseline is from another day (`__DATE__`). Rebuild the baseline today, then bisect. |
| A release build refuses: `needs a screenshot` | `fm1.toml`'s `screenshot` must exist: a square PNG ≥ 240 × 240 in the repository. Take one in the simulator (`shot screen.png` in a scenario). |
| `words.tsv: needs a '# url: …/words/' line` | The screen reader's word list needs its URL line, even if you have no site yet. |
| The same source gives another package than the release | Pillow renders the fonts into the image: pin its version (the CI uses Python 3.13 and Pillow 13.0.0), build on the same day. |
| A header change does nothing | The build sometimes misses it: `touch` the files that include it, rebuild, compare the hash. |
| The image does not fit `0x97400` / RAM is full | Big buffers to the pool, not static RAM; measure every build (the build prints image, RAM and pool). Do not drop a feature silently: list the options. |

## Installing

| You see | Cause and fix |
|---|---|
| `needs mido and python-rtmidi` | Activate the venv where they are installed (`source …/bin/activate`), or `pip install mido python-rtmidi`. |
| The installer finds no keyboard | A charge-only cable, or the MIDI port is held by a DAW or a browser tab with Web MIDI. |
| Stuck at 3 %, `USB LOST` | The fast install does not work on the SMK. The layer's installer switches to the classic install by itself; an older one needs `--classic`. |
| The screen says UPDATE MODE after an interruption | Run the same install again: the loader resumes where it stopped. |
| The installer refuses the package as not for this model | Right if it is an FM-1 package: the SMK refuses it on every path. Build with `BOARD=smk37` (and `MODEL=` for an Elite or MKE). |
| The wrong version runs after an install | An older copy was installed. Check the SHA-256 after every copy, and `--info` after every install. |
| Settings reset after an update | The settings record changed size or magic. Append new fields to the end and accept the older, shorter record. |

## On the keyboard

| You see | Cause and fix |
|---|---|
| Pitch bend stays on after letting go | The wheel's centre was tracked per loop call. Track it by time (at most one step per 250 ms), recentre after 250 ms at rest; add a calibration (CHOPPAH: GLOBAL + KNOB BANK three times). |
| A pad stays "held" after a hit | The pad settles above its base: release against the peak too (patch felucca-bsp `0002`). |
| All pad LEDs light up for a moment | The LCD and the pad LEDs share SPI1: send LED data only between LCD transfers. |
| FX, SEQ, PLAY, REC do nothing | A button loop runs to 14 (the FM-1's count): use the board's count (`FM1_NBTN` / `PLAT_SMK_NBTN`). |
| A knob turns two steps per click | One step per detent: use the layer's encoder reading, do not add your own. |
| Turning MASTER down does nothing for a while | Its virtual position ran past the top: clamp it. |
| The screen says K1–K4 where the knobs are K5–K8 | Labels taken from the FM-1: fix them behind `BOARD_SMK37`, keep the FM-1 text. |
| Debounce or hold times feel wrong | They were counted in scan frames; the SMK scans at another rate. Count in milliseconds (`plat_ms()`). |

## Releasing

| Question | Answer |
|---|---|
| Can I ship the stock V016 file so people can go back? | No: it is M-VAVE's. Link to [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs) or M-VAVE's site. |
| Can my firmware go on The Firmware Hub? | If it is tested on a real unit (from V016 and back), has its own name and maker, an open licence, and sounds you may share. A port of someone else's firmware with record samples cannot. |
| Which identity number? | `SMK-37 Pro_9XY`: with fm1-base, `--release X.Y`. It only tells versions apart in `--info`. |
