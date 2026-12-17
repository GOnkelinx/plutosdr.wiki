Part of the [digital modes overview](Digital-modes). List group **Packet**.

AX.25 packet radio on VHF/UHF FM. Every frame whose checksum is right is shown as one line
in TNC2 format: SOURCE>DESTINATION,PATH:information. Own implementation (several parallel
slicers, as in Direwolf; no code copied), in every build. Receive only.

- **Mode**: **FM** (narrow) is set when a packet decoder is chosen.
- **Tuning**: put the red line on the channel frequency. The decoders get the signal before
  the squelch, so the squelch setting does not matter.
- **Status line**: "no frames", or the number of frames and the source of the last one.

## APRS (1200 Bd)

Automatic Packet Reporting System: positions, objects, weather stations, messages and
telemetry, sent as AX.25 UI frames at 1200 baud AFSK (Bell 202, 1200/2200 Hz).

- **Frequencies**: 144.800 MHz (Europe), 144.390 MHz (North America) and 145.825 MHz (ISS
  digipeater).
- **Output**: the TNC2 line and, under it, a short summary of the APRS content: position
  (uncompressed, compressed or Mic-E), object, item, message, weather, status, telemetry or
  third-party traffic.

## Packet 1200 Bd

The same 1200 baud AFSK demodulator for packet that is not APRS (BBS, nodes, DX cluster):
only the TNC2 line, no APRS summary.

- **Frequencies**: no fixed list (**FREQUENCY** says so); use the frequency of the local
  packet channel (long press on the frequency = keypad).

## Packet 9600 Bd (G3RUH)

9600 baud FSK (G3RUH, scrambled), used on 70 cm for packet and by some satellites. It is
taken from the raw FM discriminator (without de-emphasis or filtering), not from the audio.

- **Frequencies**: no fixed list; type the channel frequency.
- **Output**: the TNC2 line, plus the APRS summary when the frame is APRS.
- 9600 baud needs a stronger signal than 1200 baud; a small tuning offset is removed by the
  decoder's level control.

## Settings

The packet decoders have no settings. Noise blanker and noise reduction are off while a
decoder runs.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
