Settings (gear) - tab **About**: which program this is, how it was built, its licence, and the
software bill of materials (SBOM): every component from other people that the program uses.

## Program

- **Version**: the version of Pluto Radio (set in the project's CMakeLists.txt).
- **Built**: date and time (UTC) of the build.
- **Build type**: Release (optimised) or Debug.
- **Compiler**, **Processor**, **C++ standard**: what the program was compiled with and for.
- **Platform**: PC window (SDL2) or Raspberry Pi screen (framebuffer + touch).

## This computer

Model, operating system, processor, memory (RAM) and how much of it is free, free storage,
temperature and how long it has been on, and the size of the **Screen** in pixels. The values are
refreshed every few seconds.

## Connected devices

The radio with its firmware, the sound outputs and microphones (with the ones **in use**), tuning
knobs, GPS, touch screen and everything on USB, with its USB number (maker:product) and speed. A device that
you plug in is shown when you open the settings again. The same information is in an exported
service log (tab Service).

## Licence

Pluto Radio is free software under the **GNU General Public License version 3** (GPL-3.0), file
COPYING in the source code. There is no warranty. The whole program is GPL-3.0 because it contains
GPL-3.0 code (js8core, the WSPR decoder, Olivia/MFSK). Every component keeps its own licence; the
SBOM below names it.

## SBOM

One line per component: name, version, licence (as an SPDX identifier such as MIT, BSD-3-Clause,
LGPL-2.1-or-later) and what it is used for. Tap a line for the details: origin (web address),
location in the source code, the file that records where it came from (PROVENANCE.md or
README.md) and, for some libraries, the version that is really loaded.

- **Libraries**: LVGL, FreeType, SDL2 (PC only), miniaudio, SoapySDR, liquid-dsp, FFmpeg, FFTW.
  Versions come from the build or are asked from the library while the program runs.
- **Third-party code**: copied unchanged into third_party/ (x6100_gui decoders, ft8_lib, js8core,
  mbelib, aicodix, ...), with the commit it was taken from.
- **Ported code and tables**: code rewritten from other programs (Olivia, MFSK, DSD tables).
- **Own decoders**: written for this program; other programs were only read as reference.
- **Fonts**: the built-in Montserrat fonts and the fallback fonts for other scripts and emoji.
- **SDR device modules**: the SoapySDR driver modules found on this computer.
- **not included in this build**: an optional part this build was made without, for example
  the decoders that need liquid-dsp or gcc in the Visual Studio build of the PC, or FFmpeg.

mbelib (DMR, D-STAR and C4FM speech) is an open implementation of patented speech codecs: check
the rules of your country, or use a licensed AMBE dongle (side panel of the decoder, page Settings).

The same list is in the source code as a machine-readable file for other tools: docs/sbom/sbom.cdx.json
(CycloneDX format, written by tools/sbom.py from src/app/sbom_table.inc).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
