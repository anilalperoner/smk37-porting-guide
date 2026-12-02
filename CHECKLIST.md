# SMK-37 port checklist

**[Türkçe](CHECKLIST.tr.md)** · [Guide](PORTING.md)

Copy this into an issue or a text file for each release and tick it off. Write down the unit and what it came from.

## Before

- [ ] Full flash backup of this unit: two identical 1 MiB dumps, `trimdat` at `0xC1224`, kept in two places
- [ ] M-VAVE `SMK-37 Pro_016.fwsc` at hand (local only)
- [ ] The keyboard on V016 (`--info`: `SMK-37 Pro_016 [running]`)

## Build

- [ ] Upstream commits pinned and written down (app, fm1-base, felucca-bsp)
- [ ] FM-1 build byte-identical to the baseline (`sha256sum -c`)
- [ ] `BOARD=smk37` build links; app image ≤ 619 520 B; static RAM measured
- [ ] Identity `SMK-37 Pro_9XY` as intended
- [ ] Host simulator scenario passes; screenshots taken
- [ ] `smk37_flash_test`, `smk37_ota_test`, `smk37_ldr_test` (with your `DUMP`), `smk37_install_test` pass
- [ ] Package SHA-256 written down

## Install

- [ ] Installed from V016 with the layer's installer (classic install), no errors
- [ ] `--info` shows the new identity
- [ ] First boot: screen, sound, no crash loop

## Controls (each one, both ways)

- [ ] 37 keys C3–C6, soft and hard: velocity follows
- [ ] Middle keys F3–G5 do what the FM-1 keys did
- [ ] Outer keys (C3–E3, G#5–C6)
- [ ] 16 pads: hit, velocity, hold, release (no stuck pads), fast double hits
- [ ] Pad LEDs: colours right, no flicker while the screen redraws
- [ ] 4 faders end to end, soft takeover, FADER BANK
- [ ] K1 MASTER: fine and coarse steps, stops at the top, comes back down at once
- [ ] K2–K8 one step per detent, right direction; KNOB BANK
- [ ] Pitch wheel: rests at zero after slow and fast pushes; mod wheel
- [ ] All 18 buttons, incl. FX, SEQ, PLAY, REC; button LEDs
- [ ] Screen labels say SMK names (K5–K8, SCALE ...), no clipped text
- [ ] Audio out (headphone / line), USB audio, USB MIDI in/out, MIDI clock if used
- [ ] Settings survive a power cycle

## Way back

- [ ] Back to V016 with the same installer: `--info` shows `SMK-37 Pro_016`
- [ ] Stock firmware works; calibration fine (keys, pads); Bluetooth pairing still there
- [ ] Back to the port again: settings handled as expected

## Release

- [ ] Source published (repo or patches + `apply.sh`), commits stated
- [ ] Licences and credits; no M-VAVE files, no dumps
- [ ] README: backup first, V016 first, install, writes / never writes, way back, tested round trip, known issues
- [ ] Release marked beta, tested units stated, SHA-256 attached
