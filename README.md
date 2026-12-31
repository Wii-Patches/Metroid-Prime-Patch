# Metroid Prime Series (Wii) — GameCube Controller & Classic Controller Patch

Play all Wii releases of the **Metroid Prime series** with a **GameCube controller** or a **Classic Controller** — no Wii Remote or sensor bar needed for the GameCube pad.

### Supported Games
- **Metroid Prime** (*New Play Control! Metroid Prime*, `R3IJ01`)
- **Metroid Prime 2: Dark Echoes** (*New Play Control! Metroid Prime 2: Dark Echoes*, `R32J01`)
- **Metroid Prime 3: Corruption** (`RM3E01` USA, `RM3P01` Europe)
- **Metroid Prime Trilogy** (`R3ME01` USA, `R3MP01` Europe)
  - FrontEnd / Loader (`main.dol` / `rs5fe_p.dol`)
  - Metroid Prime 1 (`rs5mp1_p.dol`)
  - Metroid Prime 2: Dark Echoes (`rs5mp2_p.dol`)
  - Metroid Prime 3: Corruption (`rs5mp3_p.dol`)

### Controls

#### GameCube Controller (Port 1 - No Wii Remote needed)
Plug the pad into port 1; no Wii Remote needs to be connected. While the pad is
plugged in it overrides a connected Wii Remote's buttons, stick and pointer.
- **Control Stick**: Movement / strafe
- **C-Stick**: Aiming / Pointer control
- **A**: Fire Beam / Confirm
- **B**: Jump / Cancel
- **Y**: Missile
- **X**: Morph Ball
- **L**: Lock-on / Free Look
- **R**: Fire Beam
- **Z**: Visor select
- **Start**: Pause

#### Classic Controller (Plugged into Wii Remote)
- **Left Stick**: Movement / strafe
- **Right Stick**: Aiming / Pointer control
- **A / R**: Fire Beam
- **B**: Jump
- **Y**: Missile
- **X**: Morph Ball
- **ZL**: Lock-on / Free Look
- **L**: Visor select
- **ZR**: Beam select
- **+ / -**: Pause / Map

## Install Methods

### 1. Patch your disc image (WBFS / ISO)
Run the GUI patcher (drag-and-drop):
```bash
python3 tools/gui.py
```
Or command line:
```bash
python3 tools/patch_disc.py "Metroid Prime 3 - Corruption (USA).wbfs" --cc --gc
```
The patcher extracts the image, patches `sys/main.dol` (and, for Trilogy, the
front end and the three game DOLs in `files/`), backs up the original as
`<image>.bak`, and rebuilds the disc image.

Turn off your USB loader's cheats, hook type and debugger for the patched disc:
a Gecko code handler loads into the same memory as the patch.

### 2. Riivolution (single-game discs only, untested)
Place `riivolution/<ID>.xml` on your SD card along with Riivolution. There is no
Riivolution patch for Trilogy: Riivolution patches memory once at boot, before
the front end loads the game you pick. There are no Gecko codes for the same
reason as above.

### Status
Tested in Dolphin only (Trilogy USA with a GameCube pad and no Wii Remote:
front end, Metroid Prime and Metroid Prime 2 gameplay, Metroid Prime 3's
cockpit). Not yet tested on a real Wii. How it works:
[docs/TECHNICAL.md](docs/TECHNICAL.md).

### Modded images

Disc patchers match the first four characters of the game ID (ID4), so mods can change the last two characters. The original disc ID and filename are preserved. Revision and executable patch-site checks still apply; mods that change required code may be incompatible.

Copyright (c) 2026-2027 quatric


---

## Contact

- Discord: https://discord.gg/GDsUqK498S

## Crash reports

If the patcher crashes or shows an error message, an anonymous report goes to the developer's [Sentry](https://sentry.io) so the problem can be fixed: what went wrong and where in the program, this build's name, the operating system and Python versions, and the last lines of the window's log. Disc image names are kept; folders, user names, addresses and anything you typed are not. Sentry's servers note the country and city a report comes from; the address itself is not stored. Nothing is sent while everything works.

It uses only Python's standard library, runs in the background and gives up after a few seconds, so it can't get in the way of patching. To switch it off, set the environment variable `DO_NOT_TRACK=1` (or `NO_CRASH_REPORT=1`) before opening the patcher, or create an empty file called `.wii-patches-no-crash-report` in your home folder. The code is `tools/crash_report.py`.
