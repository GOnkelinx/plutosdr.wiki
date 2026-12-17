Part of the [digital modes overview](Digital-modes). List group **Image**.

The picture is drawn line by line above the text area while it comes in; the audio spectrum
is hidden to make room. A new picture replaces the previous one; pictures are not saved.
Both decoders are own code (no extra libraries) and are in every build.

## On the screen: SSTV

![On the screen: SSTV](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_sstv.png)

| No. | What | What it does |
|---|---|---|
| **1** | Picture | The picture appears here line by line. |
| **2** | Status | Waits for the start code of a picture (VIS). |
| **3** | FREQUENCY | The usual SSTV frequencies. |

## SSTV

Slow-scan television: colour pictures sent as audio tones (1500 Hz black, 2300 Hz white,
1200 Hz sync), mostly on HF in USB.

- **Mode**: **USB** is set when the decoder is chosen.
- **Frequencies (dial, USB)**: 3.735, 7.171, 14.230, 14.233, 21.340 and 28.680 MHz.
- **Tuning**: put the red line on the dial frequency. The decoder measures the tuning
  offset from the VIS leader tone and removes it, so being a few tens of Hz off is fine.
- **Modes**: recognised from the VIS code at the start of every picture: Martin M1, M2,
  Scottie S1, S2, DX, Robot 36, Robot 72, Wraase SC2-180, PD 50, PD 90, PD 120, PD 160,
  PD 180, PD 240 and PD 290. A picture whose start (VIS) was missed is not drawn: wait for
  the next one.
- **Slant**: the line timing is fitted to the sync pulses, so a sender or sound card whose
  clock is off a little does not slant the picture.
- **Status line**: the mode and the lines received ("Martin M1  120/256"), then "... done,
  waiting for VIS". The text area notes each picture as received or interrupted.

## SSTV (FM)

The same decoder for SSTV on VHF/UHF in FM, for example the ARISS events of the
International Space Station on 145.800 MHz.

- **Mode**: **FM** (narrow) is set when the decoder is chosen.
- **Frequencies**: 145.500 and 145.800 MHz.
- For the ISS: the Doppler shift (up to +-3.5 kHz on 2 m) stays inside the FM channel; no
  retuning is needed. The squelch does not matter: the decoder gets the audio before the
  squelch.

## WEFAX

HF radiofax: weather charts sent by meteorological stations, 120 lines per minute, IOC 576,
1500 Hz black, 2300 Hz white (1900 Hz +-400 Hz).

- **Mode**: **USB**.
- **Frequencies (dial, USB)**: DWD Pinneberg 3.8531, 7.8781 and 13.8806 MHz; Northwood
  2.6166, 4.6081, 8.0381, 11.0841 and 18.2591 MHz. The dial is 1.9 kHz below the assigned
  frequency, so the signal lands on 1500-2300 Hz audio.
- **Start**: a chart starts with the start tone (300 Hz) followed by phasing lines; the
  decoder aligns the left edge of the chart on the phasing pulses and measures the true line
  period from them (slant correction). Tuning in the middle of a chart gives nothing: wait
  for the next start tone. The chart ends with the stop tone (450 Hz) or after at most 1600
  lines (13 minutes).
- **Picture**: 1024 pixels wide (the 1809 pixels of IOC 576 scaled down).
- **Status line**: "waiting for the start tone", "phasing", "line N" while drawing, then
  "N lines done, waiting for the start tone". The text area notes start and end of every
  chart.

## Settings

SSTV and WEFAX have no settings: modes, offset and line timing are measured from the signal.
Noise blanker and noise reduction are off while a decoder runs.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
