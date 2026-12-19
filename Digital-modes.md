A decoder turns a received signal into text, a picture or a list. Each mode has its own
help page with its frequencies, how to tune, what the view shows and every setting that
affects it. In the decoder view the **?** button opens the page of the decoder that is
running. Which decoders are present depends on the build: the Windows build made with Visual
Studio has no CW, FT8/FT4/WSPR and JS8 decoders.

## Overview

- **CW**: Morse code, speed measured automatically.

- [CW (Morse)](Decoder-CW)

- **Weak signal**: FT8, FT4, WSPR and JS8 (Normal, Fast, Turbo, Slow): UTC time slots,
  decoded at the end of each slot, far below the noise. FT8/FT4 QSOs and a WSPR beacon can
  also be sent.

- [FT8, FT4, WSPR, JS8](Decoders-weak-signal)

- **Keyboard**: BPSK31/63/125, QPSK31/63, RTTY 45/75 Bd, RTTY DWD weather, Olivia,
  Contestia, MFSK16/32 and Feld Hellschreiber: live typed text.

- [PSK, RTTY, Olivia, MFSK, Hellschreiber](Decoders-keyboard-modes)

- **Maritime**: NAVTEX, DSC (MF/HF) and DSC on VHF channel 70.

- [NAVTEX, DSC](Decoders-maritime)

- **Image**: SSTV (HF in USB, VHF in FM) and WEFAX weather charts.

- [SSTV, WEFAX](Decoders-pictures)

- **Packet**: APRS, packet 1200 Bd and 9600 Bd (G3RUH).

- [APRS and packet](Decoders-packet-radio-and-APRS)

- **Digital voice**: DMR, D-STAR and C4FM (YSF), with speech.

- [DMR, D-STAR, C4FM](Decoders-digital-voice)

- **LoRa**: Meshtastic (LongFast, MediumFast, ShortFast), MeshCore and free LoRa.

- [Meshtastic, free LoRa](Decoders-LoRa)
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

Tap **DECODER** (a soft key in both views). The list is grouped; **Decoder off** goes back
to the plain radio view. Choosing a decoder:

- sets the mode the decoder needs (USB for most HF modes, FM for packet and VHF SSTV ...);
- switches to the decoder view;
- shows a hint: for CW "tap the signal in the waterfall" (the decoder listens to a narrow
  channel around the red line), for the others "put the red line on the frequency".

The decoder is remembered and comes back at the next start. Its options (RTTY reverse, JS8
time correction, DMR/D-STAR/C4FM filters, ...) are in MENU > Settings > Digital
(see [Settings: Digital](Settings-Digital) and the page of each mode); the decoder
restarts with the new options when the settings close. The LoRa decoders (MeshCore,
Meshtastic, LoRa adjustable) have a **Settings** button in the decoder view instead.

### On the screen: Choosing a decoder

![On the screen: Choosing a decoder](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_decoder.png)

| No. | What | What it does |
|---|---|---|
| **1** | Decoder off | Back to the radio screen. |
| **2** | Decoders | Grouped by kind. Scroll for weak signal, maritime, image, packet, digital voice and LoRa. |

## Decoder view

- Top: the frequency (tap a digit = tuning step, long press = keypad, as on the main
  screen), the mode, the S-meter, the decoder name with its status ("searching for signal"
  while it has nothing), the time and the date, and **?** for the help page of the running decoder.
- Left: the spectrum and the waterfall; tap or drag to tune, as on the main screen.
- Right: **AUDIO 0 - 4 kHz**, the spectrum of the audio the decoder gets (hidden for picture
  decoders, Hellschreiber, FT8/FT4 and LoRa), the picture of an SSTV/WEFAX decoder, the node table of the
  LoRa decoders, the FT8/FT4 list or the WSPR beacon (see [Transmit apps](Transmit-apps)) and
  the decoded text (the oldest text is dropped after about 4000 characters).

Soft keys in the decoder view: **DECODER**, **FREQUENCY**, an empty key, **TEXT** (clears the
text), **SPECTRUM**, **TRANSMIT** and **MENU**. In CW mode **TEXT** becomes **CW KEYER**
(see [CW keyer](Transmit-apps#cw-keyer)). Noise blanker and noise reduction are off while a
decoder runs (the chips show NB- / NR-).

### On the screen: The decoder screen (APRS)

![On the screen: The decoder screen (APRS)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_aprs.png)

| No. | What | What it does |
|---|---|---|
| **1** | Frequency | Tap a digit = tuning step, hold it = type a frequency. |
| **2** | SQL | Squelch. The decoder keeps working when the sound is muted. |
| **3** | GAIN | Gain of the receiver. Tap twice = 0 dB. |
| **4** | TX | Transmit power of this screen. |
| **5** | S/Po meter | Signal level, on transmit the power. Drag left or right on it to set the squelch. |
| **6** | Decoder | The decoder in use and what it is doing. |
| **7** | Clock | Opens the world clock. |
| **8** | ? | Help of this decoder. |
| **9** | Bar | The same keys as on the main screen, shorter names. Drag sideways for the last one. |
| **10** | Spectrum and waterfall | Tap a signal to put the red line on it. |
| **11** | Audio spectrum | What the decoder hears. |
| **12** | Text | The decoded text appears here. |
| **13** | DECODER | Another decoder, or off. |
| **14** | FREQUENCY | The usual frequencies of this mode, or your own. |
| **15** | MEMORY | The memory channels. |
| **16** | TEXT | Clears the text. |
| **17** | SPECTRUM | How much spectrum is shown. |
| **18** | TRANSMIT | Transmitter on and off. With LoRa: type a message. |
| **19** | MENU | Settings, instruments and DATV. |

## Frequency

**FREQUENCY** lists the usual frequencies of the decoder (for example the NAVTEX, WEFAX or
FT8 dial frequencies); a tap tunes the red line there. **Custom frequency...** (the last button) types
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
it changes only with **FREQUENCY**, not with the tuning knob (RC-28), the mouse wheel, a tap in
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
