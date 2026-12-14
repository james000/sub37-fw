# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Unofficial firmware mods for the Moog Subsequent 37 / Sub 37, **firmware 1.2.0 only**. The `sub37fw` Python package decodes Moog's SysEx update, applies word-level patches to the main (C28x) image and structured edits to the panel (ARM) image, and re-encodes four `.syx` step files. Moog's firmware is not in the repo and must never be committed (`firmware/`, `work/`, `runs/`, `*.syx`, `*.bin`, `*.hex`, `*.zip` are gitignored). The user's goal going forward is to fix further stock-firmware bugs, using what is recorded here plus new decompilation (e.g. Ghidra).

## Commands

```
source .venv/bin/activate            # existing venv; else: python3 -m venv .venv && pip install -e '.[test]'
pytest                               # all tests
pytest tests/test_lfo_fade.py -k hold   # one file / one test
sub37fw extract firmware/*1.2.0*.zip -o work/extract     # flat images; several tests/analysis scripts expect work/extract/
TI_CGT_C2000=/path/to/ti-cgt-c2000_x.y.z python patches/<mod>/build.py   # rebuild a patch's JSON spec after editing its C
```

The full everyday build command (all `--patch` and `--panel-patch` arguments, in order) is in README.md "Quick start"; keep it, the README's mod list and `docs/user-guide.md` in sync when adding a mod.

Test skipping: tests needing Moog's zip look in `firmware/` or `$SUB37_FIRMWARE`; `*_target.py` tests need `TI_CGT_C2000` (they run `build.py` and execute the compiled code in `analysis/c28x_textemu.py`); panel render tests need `unicorn` and `work/extract/`. A green run with many skips may not have tested much; check `pytest -rs`. The `test_measure_*` tests and `test_panel_space.py` fail (rather than skip) with `ModuleNotFoundError` without `mido`, `capstone` and `matplotlib`. Install those directly (`pip install capstone mido matplotlib unicorn`): `pip install -e '.[measure]'` fails on this Linux box because `python-rtmidi` needs the ALSA headers (`libasound2-dev`), and the tests don't need rtmidi or sounddevice. With unicorn installed, the full suite takes about 3 minutes.

On this machine the TI tools are at `../ti-cgt-c2000_25.11.1.LTS` (`export TI_CGT_C2000=$(realpath ../ti-cgt-c2000_25.11.1.LTS)`). With that set, `work/extract/` populated and `keystone-engine` installed (in the `analysis` extra; `patches/info/build.py` assembles its panel Thumb routines with it), all 283 tests run and pass with none skipped. The target tests run every `build.py`, which rewrites `patches/*/*.json`. With 25.11.1 they come out identical to the committed specs, so after a test run `git status` should show no spec changes unless C sources were edited.

## Architecture

**Two processors, two images.** Main = TI C28x (F28069, FPU32), word-addressed, image starts at word 0x3D8000; runs engine, MIDI, knobs, arp, update handler. Panel = TM4C123 Cortex-M4F, byte-addressed from 0, runs display/menus/buttons; linked to main by SPI. Steps 1-2 of an update are the main image, steps 3-4 the panel. The synth computes image checksums itself, so patches never fix checksums.

**`src/sub37fw/`**: `sysex.py`/`update.py`/`release.py` = update format (documented in `docs/format.md`; round-trips Moog's files byte for byte, tested); `images.py` = image containers; `patch.py` = applies main-image JSON specs; `panelpatch.py` = panel edits (code word replacements, appended Thumb routines with relocations, new menu rows/pages/option strings, free-space reuse); `cli.py` = `info` / `extract` / `build`.

**A main-image mod** (`patches/<name>/`): `<name>.c` (+ optional `<name>_stubs.asm` for hook glue that must preserve registers), `<name>.cmd` linker file placing it at a fixed free-flash address, `build.py` (compiles with `cl2000`, disassembles with `dis2000`, emits the spec), and the generated `<name>.json`. A spec has `blocks` (new code, each with `expect`: `"erased"` or `"reclaimed:sscanf"`) and `hooks` (call sites rewritten, usually to `LCR <entry>`, each carrying the stock `old` words). `patch.py` verifies every word against stock and refuses overlapping patches, so a hook with wrong `old` words fails loudly; never weaken that check. `build.py` HOOKS tables hold the addresses and the label explaining what the stock instruction was.

**Space is the main constraint.** Stock main flash has 284 free words (0x3EFADE-0x3EFBF9; nothing may be written at or above 0x3EFBFA). `hexscan` replaces TI's `sscanf` and frees ~4,100 words (map in `docs/data/free_space_sscanf_1.2.0.json`); almost every mod depends on it and only ~475 words remain. Pick a free run not used by another patch's `.cmd`. Panel flash is also near 64 KiB (`docs/data/panel_free_1.2.0.json`, `analysis/panel_reach.py`). Ideas for reclaiming space are in `docs/roadmap.md` "Infrastructure".

**Persistent settings** use spare/reserved preset parameter slots (parameter index = NRPN − 400; table of 10-word entries at 0x11440). Which slots are already taken by which mod is recorded in `docs/notes.md`; check before claiming one.

**Host tests** compile the same mod C file with the system `cc` against a harness that `#define`s the firmware hooks (`HOST`, `SETTER`, `PARAM_VALUE`, `NOW`, ...) and drive it via ctypes. Mod C sources therefore route every firmware access through such macros; keep that pattern so new code stays host-testable.

## Reverse-engineering knowledge

- `docs/notes.md` is the running log of findings: function addresses and roles, object/field offsets, the parameter/knob/MIDI paths, KNOB SHIFT, buttons and button codes, LEDs, arp, clocks, LFOs, modulation routing, panel menu structure, the main-panel link. **Read the relevant section before tracing anything new, and append new findings there** (dated, with what each rests on, e.g. "traced", "on hardware").
- `docs/roadmap.md` lists candidate fixes/features and open tests; update it when something is done.
- Naming convention: C28x functions are `fn_XXXXXX` by 22-bit **word** address (from `analysis/c28x_disasm.py`'s annotated listing, `work/c28x/main_annotated.dis`); panel functions are `fn_XXXX` by byte address. When importing Ghidra output, map its addresses to these names (C28x is word-addressed, panel is Thumb with odd function pointers) so findings line up with existing notes.
- `analysis/` tools: `c28x_disasm.py` (listing), `c28x_cinit.py` (initial RAM image), `c28x_reach.py` (code reachable only via a function, for reclaiming space), `c28x_textemu.py` (C28x interpreter used by target tests), `cla_graph.py` (CLA modulation graph), `arm_periph.py`, `panel_reach.py`, `panel_render.py` (renders panel screens to PNG via unicorn; useful to check a panel edit without hardware). Usage is in each script's docstring.
- Hardware verification is the user's: changes are flashed and checked on a real unit, and notes record what was confirmed on hardware versus only traced. Don't claim a fix works on the synth unless the user reports it. Never send SysEx command 0x26 (factory wave-calibration mode).

## Conventions

- Commit messages: `<mod or area>: <what changed>` in lowercase (e.g. `lfo_fade: ...`, `notes: ...`, `roadmap: ...`).
- Docs are plain, measured prose with concrete addresses and numbers; match that style.
