Opened from **Choose channel...** in the QO-100 DATV screen: in the receive view (panel
**Channel**) for the receive memory channels, in the transmit view (panel **Channel +
modulation**) for the transmit memory channels. The title reads **QO-100 wideband: channels**;
**Back** goes back to the DATV screen. This screen programs the memory channels: tuning happens
with a tap on a memory channel in the row at the bottom.

At the top the wideband transponder from 10490.75 to 10499.75 MHz, with a MHz scale under it. The
receiver sees 2 MHz of it at a time (sample rate 2.048 MS/s, "Own receiver: 2 MHz around the
tuning"): that part shows the spectrum, the rest stays dark. The red line is where the receiver is
tuned (from the transmit view: the downlink of your uplink).

Under it the **BATC band plan** (version 3), one row per section:

- **Beacon** 10491.5 MHz (1500 kS DVB-S2 QPSK 4/5): too wide for this receiver; it cannot be kept.
- **Wide** W1-W3 at 10493.25, 10494.75 and 10496.25 MHz: 1000 and 1500 kS (1000 kS here).
- **Narrow** N1-N14, 10492.75 to 10499.25 MHz every 500 kHz: 500, 333 and 250 kS (N10-N14: 333
  and 250 kS only).
- **Very narrow** V1-V27, 10492.75 to 10499.25 MHz every 250 kHz: 125, 66 and 33 kS (the boxes
  only show the number).

A green box holds a signal (at least 3 dB above the noise in the part the receiver sees), a blue
one is selected. When the screen opens the channel of the receiver is selected (else the nearest
one of its kind). Tap a box: under the rows its name and downlink frequency, the uplink frequency,
the symbol rates the plan allows there ("Uplink 2405.250 MHz · band plan 250 - 500 kS") and its
level: "Occupied: 8.2 dB above the noise", "Free (1.0 dB)", or "Outside the own receiver's 2 MHz:
tune there to see it". Choose the symbol rate in the list next to it (Narrow: 333 kS at first),
then:

- **Favourite** / **Remove favourite**: keeps the channel with this symbol rate in the row at the
  bottom (with a tick, e.g. "N10 333 kS"), or takes it away. These are the **receive memory
  channels**. A tap on one receives there (the picker stays open; when **Receive own signal** was
  on in the transmit view it is switched off). **+ Own channel** keeps the frequency and symbol
  rate the receiver uses now (tuned by hand). With any receive memory channels the keys **&lt; Ch** /
  **Ch >** of the receive view step through them (whether anyone is on them or not); without any
  they go to the next occupied channel.
- Opened from the **transmit view** the row holds the **transmit memory channels** ("TX ..."),
  apart from the receive ones: **TX memory** / **Remove TX memory** keeps the channel or takes it
  away; a tap on one sets the uplink and symbol rate of that channel, closes the picker and shows
  the transmit view (it does not start transmitting; on air the transmitter stops and starts
  again on the new channel). **+ Own channel** keeps the transmit channel now. The keys **&lt; Ch** /
  **Ch >** of the transmit view step through these, also on air; without any they step through the
  narrow channels N1-N14 in turn, skipping those the BATC spectrum shows busy (the symbol rate is
  kept within the channel's range).

A transmit memory channel leaves the picture size and frame rate as they are
(see [Channel + modulation](DATV#channel--modulation)). The tuning knob moves to the next channel of the
same section.

- [Back to DATV](DATV)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
