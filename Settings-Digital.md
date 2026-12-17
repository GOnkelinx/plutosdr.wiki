Settings of the decoders. A decoder reads them when it starts: the running decoder is started
again when the settings dialog closes. Each mode, with all its settings, is described on its
own page (links below each part).

## On the screen: Tab Digital

![On the screen: Tab Digital](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_digital.png)

| No. | What | What it does |
|---|---|---|
| **1** | Voice decoder | Software, or an AMBE dongle (ThumbDV). |
| **2** | Dongle port | Where the dongle is connected. |
| **3** | Dongle speed | 460800 for a ThumbDV. |
| **4** | RTTY reverse | Swap mark and space when the text is nonsense. |
| **5** | JS8 time correction | When your clock or that of the others is off. |

## Digital voice

- **Voice D-STAR/DMR/C4FM**: **mbelib (software)** decodes the speech in the program (default),
  **AMBE dongle (ThumbDV, DV3000)** uses a licensed AMBE chip on a USB serial port.
- **Dongle port**: the serial port of the dongle (no serial port found = none plugged in).
- **Dongle speed**: 460800 baud (ThumbDV, default) or 230400 baud (DV3000).

- [Digital voice decoders](Decoders-digital-voice#speech-settings)

## RTTY and JS8

- **RTTY reverse (mark/space)**: swaps mark and space (signals sent the other way round).
- **JS8 time correction**: -2000 to +2000 ms in steps of 50 ms. JS8 (and FT8) need the clock
  right to well under a second; use it when the computer clock is off and cannot be set.

- [RTTY decoders](Decoders-keyboard-modes#rtty-45-bd-and-75-bd)
- [JS8 decoder](Decoders-weak-signal#js8)

## LoRa and Meshtastic

The settings of the LoRa decoders (Meshtastic channels, LoRa adjustable, MeshCore channels,
radio and region scopes) are no longer in this tab: start the decoder and tap **Settings** in
the decoder view.

- [LoRa decoders](Decoders-LoRa#settings)
- [MeshCore settings](MeshCore#settings-window)

## DMR

- **Time slot**: Both (default), TS1 or TS2.
- **Colour code**: All (default) or CC 0-15.
- **Talkgroups (empty = all)**: only these talkgroups, separated by commas, e.g. 206,2061,9.
- **Own DMR ID**: your DMR ID (e.g. 2060123), marks calls to you.

- [DMR decoder](Decoders-digital-voice#dmr)

## D-STAR and C4FM

- **D-STAR repeater (empty = all)**: only traffic of this repeater, e.g. ON0LB  B (callsign
  plus module letter).
- **C4FM DG-ID**: All (default) or 1-99: only traffic with this DG-ID.

- [D-STAR decoder](Decoders-digital-voice#d-star)
- [C4FM decoder](Decoders-digital-voice#c4fm-ysf)
- [All digital modes](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
