# OpenAM-R2

Bi-timbral clean-room polysynth plugin modeled on the Prophet Rev2, pre-loaded with Alan Marcero's 128 Prophet '08 programs. No proprietary firmware or ROM files are required. It plays '08 dumps in a dedicated '08 mode and reads both Prophet '08 and Prophet Rev2 SysEx program dumps.

Unofficial clean-room project: unaffiliated with and not endorsed or supported by any hardware manufacturer.

![OpenAM-R2 front panel](docs/screenshots/preview.png)

[Download the latest release](https://github.com/alanmarcero/OpenAM-R2-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins at alanmarcero.com/plugins](https://alanmarcero.com/plugins)

## Beta status

All plugins in this collection are in beta. The Windows build is the main release target for now; macOS and Linux builds may lag behind. Behavior and layout can change between releases as the engine improves.

## Features

- Two independent layers (A and B) playable in Single, Stack (`STACK A+B`), or Split (`SPLIT A|B`) mode.
- Per-layer synthesis engine: two oscillators with SHAPE MOD and SYNC, SUB OCTAVE, Gaussian NOISE, 2-pole or 4-pole Curtis-style OTA low-pass filter with AUDIO MOD, three envelopes with per-sample smooth asymptotic release tails below `-96 dB`, four LFOs, eight modulation slots, onboard effect, arpeggiator, gated sequencer, and poly sequencer.
- Global polyphony selectable between 8, 16, and 24 voices (12 per layer in Stack/Split), plus mono and polyphonic UNISON (1 to 24 voices, or CHORD) with direct front-panel `UNISON`, `POLY`, `ANALOG`, `VOICES`, `DETUNE`, and `SPREAD` controls, Rev2 KEY MODE, CHORD memory, and selectable **Analog 60%** (default), **Analog Full**, or **Classic** Unison Models.
- Pre-loaded with Alan Marcero's 128 Prophet '08 factory programs (2-001 through 2-128), played in '08 mode when loaded from '08 dumps, with `.oamr2` and `.syx` import/export and `.mid` import.
- Two-page panel: FRONT replicates the Rev2 panel; EDIT exposes every Layer A and Layer B parameter across three views, with right-click Lock Param, CC Assignment, and Value submenus. Both pages sit above a Prophet Rev2 61-key onscreen keyboard (C2-C7) with full-height walnut end cheeks and matte-black knurled PITCH and MOD wheels.

## Screenshots

Illuminated FRONT panel with active ARP, PLAY, 4 POLE, and CUTOFF display readout:

![OpenAM-R2 illuminated front panel](docs/screenshots/lit.png)

EDIT page, view 1 (Oscillators, Filter, Amplifier):

![OpenAM-R2 EDIT page Oscillators, Filter, and Amplifier](docs/screenshots/edit.png)

EDIT page, view 2 (LFOs, Modulation Matrix, Effect):

![OpenAM-R2 EDIT page LFOs, Modulation, and Effect](docs/screenshots/edit2.png)

EDIT page, view 3 (Gated Sequencer, Poly Sequencer, Arpeggiator, Global):

![OpenAM-R2 EDIT page Sequencers, Arpeggiator, and Global](docs/screenshots/edit3.png)

## Formats and installation

Install automatically with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest), or download an archive from [Releases](https://github.com/alanmarcero/OpenAM-R2-releases/releases/latest) and copy the plugin bundle to your system folder:

| Platform | Formats | Standard plugin location |
|---|---|---|
| Windows | VST3, CLAP, Standalone | `C:\Program Files\Common Files\VST3\` and `C:\Program Files\Common Files\CLAP\` |
| macOS | VST3, AU, CLAP, Standalone | `~/Library/Audio/Plug-Ins/VST3/`, `~/Library/Audio/Plug-Ins/Components/`, and `~/Library/Audio/Plug-Ins/CLAP/` |
| Linux | VST3, LV2, CLAP, Standalone | `~/.vst3/`, `~/.lv2/`, and `~/.clap/` |

User `.oamr2`, `.syx`, and `.mid` programs load from `Documents/OpenAM-R2/Programs`. Source code is available at [alanmarcero/OpenAM-R2](https://github.com/alanmarcero/OpenAM-R2).

## License and notice

Released under the Mozilla Public License 2.0 (MPL-2.0), continuing from REEVES. Bundled UI font (`Saira`) uses the SIL Open Font License 1.1. Prophet, Prophet '08, and Prophet Rev2 are product model names used solely for factual compatibility reference.
