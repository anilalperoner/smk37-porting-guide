# SMK-37 porting guide

**[Türkçe](README.tr.md)**

How to bring an **M-VAVE FM-1** firmware built on [fm1-base](https://github.com/charlesvestal/fm1-base) to the
**M-VAVE SMK-37 Pro** keyboard: the board layer, the control mapping, the flash rules, testing on a computer and on
the keyboard, the way back to stock, and the release.

Written from two real ports, both running on an SMK-37 Pro:

| Firmware | What | Repository |
|---|---|---|
| CHOPPAH | profikid's Amen-break chopper for the FM-1, ported | [choppah-smk37-pro](https://github.com/anilalperoner/choppah-smk37-pro) |
| YANKI | an original mono synth with a space delay, written on fm1-base for the SMK | [yanki-smk37-pro](https://github.com/anilalperoner/yanki-smk37-pro) |

## Read

1. **[smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup)**: the full flash backup. Before anything else.
2. **[PORTING.md](PORTING.md)**: the guide, step by step.
3. **[CHECKLIST.md](CHECKLIST.md)**: what to test before a release.
4. **[FAQ.md](FAQ.md)**: build, install and device problems met on the way, and their fixes.
5. **[hello-smk37](https://github.com/anilalperoner/hello-smk37)**: a starter firmware that reads every control. Copy it to
   begin your own.
6. **[smk37-switch](https://github.com/anilalperoner/smk37-switch)**: move a keyboard between firmwares while you test.
7. **[awesome-smk37](https://github.com/anilalperoner/awesome-smk37)**: every SMK-37 firmware, tool and document.

SLOOP or Felucca fork? Their layer and steps are in genkigenki's
[fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37) port kit (`docs/03-porting-steps.md`). The kit is also the
reference for the hardware and the update protocol; this guide builds on it.

![What a port is made of](docs/img/layers.svg)

## In one screen

- The SMK-37 Pro and the FM-1 share the chip (JieLi AC791N), the update path and the boot ROM. A port is a board
  layer plus a mapping of the extra controls.
- Everything SMK sits behind `BOARD=smk37`; **the FM-1 build stays byte-identical**.
- The firmware writes only the app area, its store and the update staging. **Never** `0x0–0x3FFF`,
  `0xC0000–0xC1FFF` (Bluetooth + calibration), `0xF4000–0xFDFFF`, `0xFF000–`.
- Install from the stock **V016**; go back to V016 with the same installer. Classic install on the SMK.
- Identity `SMK-37 Pro_9XY`. No M-VAVE files or flash dumps in any repository.

Unofficial; not affiliated with M-VAVE. Flashing is at your own risk.

## Credits and licence

Built on the work of genkigenki ([fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37)), Charles Vestal
([fm1-base](https://github.com/charlesvestal/fm1-base)), Leo Kuroshita ([felucca-bsp](https://github.com/hugelton/felucca-bsp)),
profikid ([CHOPPAH](https://github.com/profikid/fm1-break-choppah)), illuminus5 ([Skiff](https://github.com/illuminus5/skiff))
and kagaimiq ([jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool)). Text by Anıl Öner
([aniloner.com](https://aniloner.com)), MPL-2.0 ([LICENSE](LICENSE)). Corrections welcome: open an issue.
