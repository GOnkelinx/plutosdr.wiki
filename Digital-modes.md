A decoder turns a received signal into text, a picture or a list. Each mode has its own
help page with its frequencies, how to tune, what the view shows and every setting that
affects it. In the decoder view the **?** button opens the page of the decoder that is
running. Which decoders are present depends on the build: the Windows build made with Visual
Studio has no CW, FT8/FT4/WSPR and JS8 decoders.

## Overview

- **CW**: Morse code, speed measured automatically. Chosen with **CW** under the analog modes in MODE.

- [CW (Morse)](Decoder-CW)

- **Weak signal**: FT8, FT4, WSPR, JS8 (Normal, Fast, Turbo, Slow), FST4, Q65, JT65 and
  MSK144 (meteor scatter), PI4 and OPERA beacons: UTC time slots,
  decoded at the end of each slot, far below the noise. FT8/FT4 QSOs and a WSPR beacon can
  also be sent.

- [FT8, FT4, WSPR, JS8, FST4, Q65, JT65, MSK144, PI4, OPERA](Decoders-weak-signal)

- **Keyboard**: BPSK31/63/125, QPSK31/63, RTTY 45/75 Bd, RTTY DWD weather, Olivia,
  Contestia, MFSK16/32, DominoEX, THOR, MT63, Feld Hellschreiber and FSQ: live typed text.

- [PSK, RTTY, Olivia, MFSK, DominoEX, THOR, MT63, Hellschreiber, FSQ](Decoders-keyboard-modes)

- **Maritime**: NAVTEX, SITOR-B and SITOR-A telex, DSC (MF/HF), DSC on VHF channel 70, AIS ship tracking,
  Inmarsat-C EGC (SafetyNET maritime safety information from the satellite, 1.5 GHz) and DGPS beacons.

- [NAVTEX, SITOR, DSC, AIS, DGPS](Decoders-maritime)

- **Broadcast**: RDS-TMC traffic messages of FM stations; DRM digital radio on short and medium wave
  (station information and audio); DRM+ on VHF (station information and audio).

- [RDS-TMC, DRM, DRM+](Decoders-broadcast)

- **Time signals**: DCF77, MSF, TDF (LF), WWV/WWVH, RWM and BPM: date, time, DUT1.

- [Time signals](Decoders-broadcast#dcf77-time-signal)

- **Weather**: RS41, M10/M20, DFM, RS92, iMet, LMS6 and MRZ-N1 radiosondes (weather balloons, 400-406 MHz): position, height, climb;
  Horus Binary amateur balloons; Meteor-M LRPT weather satellite pictures (137 MHz).

- [Radiosondes, weather satellites](Decoders-weather)

- **Satellite**: FUNcube telemetry (AO-73, 145.935 MHz) and ORBCOMM satellites (137 MHz): which satellites
  are heard, their position and channels; GPS L1 (1575.42 MHz): your own position from the GPS
  satellites (needs an active antenna); Iridium ring alerts (1626 MHz).

- [FUNcube, ORBCOMM, GPS, Iridium](Decoders-satellites)

- **Sensors**: 433/868 MHz weather sensors and remotes (like rtl_433): Nexus, LaCrosse, Fine Offset,
  Oregon Scientific, Bresser, EV1527/PT2262, tyre pressure, alarm sensors and doorbells.

- [ISM sensors](Decoders-sensors)

- **Image**: SSTV (HF in USB, VHF in FM), WEFAX weather charts and HamDRM (digital SSTV).

- [SSTV, WEFAX, HamDRM](Decoders-pictures)

- **Packet**: APRS, packet 1200 Bd and 9600 Bd (G3RUH).

- [APRS and packet](Decoders-packet-radio-and-APRS)

- **Pagers**: POCSAG 512, 1200 and 2400 Bd; FLEX 1600/3200/6400 (P2000); EFR teleswitch (LF).

- [POCSAG and FLEX pagers, EFR](Decoders-pagers)

- **Tone signalling**: 5-tone selcall (CCIR, EEA, EIA, ZVEI), recognised by itself; Motorola MDC1200;
  ALE 2G calls on HF; HF selcall (CCIR 493-4), Kenwood FleetSync, UV-K5 messenger texts and R09 tram / bus
  telegrams.

- [Selcall, MDC1200, ALE, CCIR 493, FleetSync, UV-K5, R09](Decoders-tone-signalling)

- **Aviation**: ADS-B aircraft on 1090 MHz (callsign, altitude, position, speed) and the ACARS
  datalink on VHF AM, VDL Mode 2 (136.975 MHz), HFDL on short wave and UAT (978 MHz, United States only); SELCAL calls and
  VOR beacons (radial and identifier); ILS localizer and glide slope, marker beacons, GBAS VDB (stations, approaches); Inmarsat Aero (ACARS to aircraft over the oceans, 1545 MHz).

- [ADS-B, ACARS, VDL2, HFDL, UAT, SELCAL, VOR, ILS, GBAS, Inmarsat Aero](Decoders-aviation)

- **Networks**: what networks say about themselves (never calls or identities of telephones): DECT base
  stations (cordless telephones, 1.9 GHz) TETRA cells (professional radio networks,
  380-400 MHz), GSM cells (2G mobile networks, 900/1800 MHz), LTE cells (4G: cell ID, bandwidth,
  antennas) and NB-IoT cells; Sigfox uplinks (868 MHz) and Bluetooth LE advertisements (2.4 GHz).

- [DECT, TETRA, TETRAPOL, GSM, LTE, NB-IoT, Sigfox, BLE](Decoders-networks)

- **Digital voice**: DMR, D-STAR, C4FM (YSF), NXDN48, dPMR, M17 and FreeDV (700D, 700E, 1600), with speech; P25 phase 1 (identities only).

- [DMR, D-STAR, C4FM, NXDN, dPMR, P25, M17, FreeDV](Decoders-digital-voice)

- **LoRa**: Meshtastic (LongFast, MediumFast, ShortFast), MeshCore, LoRa-APRS and free LoRa.

- [Meshtastic, LoRa-APRS, free LoRa](Decoders-LoRa)
- [MeshCore](MeshCore)

- **Satellite**: the text of QO-100's beacons: **QO100-P3** (the middle beacon, 400 bit/s PSK
  text, 8 lines of 64 characters) and **QO100-MM** (the multimedia beacon, 2400 Bd 8APSK: DX
  spots and CW skimmer reports). Choosing one tunes to the beacon in USB; the multimedia beacon
  uses a wider receive filter (100-4100 Hz). Needs the QO-100 receive set-up (LNB, see
  [Transverter](Settings-Transverter)).

The HF modes need an SDR that reaches HF: the ADALM-Pluto starts at 70 MHz, so use an HF
upconverter with a transverter profile (see [Transverter](Settings-Transverter)).
All decoders receive; sending is only possible for FT8/FT4, WSPR (see
[Transmit apps](Transmit-apps)), CW (keyer) and MeshCore group messages.

## Choosing a decoder

Tap **MODE** (a soft key in both views). Under the analog modes the decoders follow in groups;
an analog mode goes back to the plain radio view. Choosing a decoder:

- sets the mode the decoder needs (USB for most HF modes, FM for packet and VHF SSTV ...);
- switches to the decoder view;
- shows a hint: for CW "tap the signal in the waterfall" (the decoder listens to a narrow
  channel around the red line), for the others "put the red line on the frequency".

The decoder is remembered and comes back at the next start. Its options (RTTY reverse, JS8
time correction, DMR/D-STAR/C4FM filters, the AMBE dongle, ...) are in the side panel, page
**Settings** (see the page of each mode); the decoder restarts with a changed option at once.
They are no longer in MENU > Settings. The LoRa decoders (MeshCore,
Meshtastic, LoRa adjustable) have a **Settings** button in the decoder view instead.

### On the screen: Choosing a decoder

![On the screen: Choosing a decoder](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_decoder.png)

| No. | What | What it does |
|---|---|---|
| **1** | Decoders | MODE in the decoder view: grouped by kind, blue = the decoder in use. Scroll up for the analog modes: one of them goes back to the radio screen. |

## Decoder view

- Top: the same top band as the main screen (frequency, mode, meters, volume, transmit power,
  time and date); it stays in every view.
- Panel on the right, page **Decoder**, at the top: the decoder name with its status ("searching
  for signal" while it has nothing) and **?** for the help page of the running decoder.
- Left: the spectrum and the waterfall; tap or drag to tune, as on the main screen.
- Right: **AUDIO 0 - 4 kHz**, the spectrum of the audio the decoder gets (hidden for picture
  decoders, Hellschreiber, FT8/FT4 and LoRa), the picture of an SSTV/WEFAX decoder, the node table of the
  LoRa decoders, the FT8/FT4 list or the WSPR beacon (see [Transmit apps](Transmit-apps)) and
  the decoded text (the oldest text is dropped after about 4000 characters).

Soft keys in the decoder view: **MODE**, **PRESET**, **MEMORY**, **TEXT** (clears the
text), **SPECTRUM**, **TRANSMIT** and **MENU**. In CW mode **TEXT** becomes **CW KEYER**
(see [CW keyer](Transmit-apps#cw-keyer)). Noise blanker and noise reduction are off while a
decoder runs (the chips show NB- / NR-).

### On the screen: The decoder screen (APRS)

![On the screen: The decoder screen (APRS)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_aprs.png)

| No. | What | What it does |
|---|---|---|
| **1** | Volume | Speaker and microphone, as on the main screen. |
| **2** | TX POWER | Transmit power of this screen. |
| **3** | SQL | Squelch. The decoder keeps working when the sound is muted. |
| **4** | GAIN | Gain of the receiver. Tap twice = 0 dB. |
| **5** | Frequency | Tap a digit = tuning step, hold it = type a frequency. |
| **6** | Meter | Signal level, on transmit the power. Drag left or right on the S/Po bar to set the squelch. |
| **7** | Transmit box | Transmit frequency. |
| **8** | Clock | Opens the world clock. |
| **9** | Bar | The same keys as on the main screen. |
| **10** | Spectrum and waterfall | Tap a signal to put the red line on it. |
| **11** | Lips | The pages of the side panel: Decoder, Settings. Tap the open lip or the arrow below to close the panel; drag a lip to change its width. |
| **12** | Decoder | The decoder in use and what it is doing. |
| **13** | ? | Help of this decoder. |
| **14** | Audio spectrum | What the decoder hears. |
| **15** | Text | The decoded text appears here. |
| **16** | MODE | Another decoder, or an analog mode to go back to the radio view. |
| **17** | PRESET | The usual frequencies of this mode, or your own. |
| **18** | MEMORY | The memory channels. |
| **19** | TEXT | Clears the text. |
| **20** | SPECTRUM | How much spectrum is shown. |
| **21** | TRANSMIT | Transmitter on and off. With LoRa: type a message. |
| **22** | MENU | Settings, instruments and DATV. |

## Preset

**PRESET** lists the presets of the decoder: its usual frequencies (for example the NAVTEX, WEFAX or
FT8 dial frequencies) or named channels (MeshCore regions, Meshtastic EU 868 / EU 433 / US,
LoRa-APRS Europe / UK). A tap tunes the red line there and sets what the decoder needs on that
channel: simplex (no repeater shift, reverse off), no CTCSS / DCS tones and the squelch open.
A MeshCore preset also sets its radio: bandwidth, spreading factor and coding rate (as in the
MeshCore apps, e.g. EU/UK (Narrow) = 869.618 MHz, 62.5 kHz, SF8, CR 4/8); the decoder restarts
with them. A LoRa channel set by hand that matches no preset is listed first as **Own setting**. **Custom frequency...** (the last button) types
any frequency. The current frequency is highlighted; a decoder without fixed frequencies
only offers **Custom frequency...**. With a LoRa decoder (MeshCore, Meshtastic, LoRa adjustable) the
chosen frequency is its channel: it is remembered (MeshCore: also the send frequency), listed
first, and the red line goes there when the decoder is chosen.

Frequencies the receiver cannot reach stay in the list but are greyed out and cannot be chosen;
the window title then shows the range of the device. An ADALM-Pluto covers 70 MHz - 6 GHz, so the
HF frequencies of SSTV, WEFAX, NAVTEX or FT8 are grey; with an RTL-SDR (from 24 MHz), a HackRF or
a LimeSDR the ones in its range can be chosen. A typed frequency outside the range is refused.

The frequency at the top of the decoder view works as in the radio view: the tuning knob (RC-28),
the mouse wheel and the keyboard tune, a tap on a digit chooses the tuning step and holding it
opens the keypad. Only with a LoRa decoder (MeshCore, Meshtastic, LoRa adjustable) the frequency is a fixed channel:
it changes only with **PRESET**, not with the tuning knob (RC-28), the mouse wheel, a tap in
the spectrum / waterfall or on the frequency.

- [MeshCore (LoRa)](MeshCore)


### On the screen: FREQUENCY

![On the screen: FREQUENCY](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_rtty_freq.png)

| No. | What | What it does |
|---|---|---|
| **1** | Usual frequencies | Tap one to tune to it. Blue = the present one. Grey = out of reach of this radio. |
| **2** | Custom frequency... | Type another one. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
