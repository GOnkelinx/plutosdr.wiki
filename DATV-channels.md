Opened from **Band plan + spectrum...** in the DATV screen. **&lt; Back** goes back to the DATV screen.

At the top the wideband transponder from 10490.75 to 10499.75 MHz. The receiver sees 2 MHz of it
at a time (sample rate 2.048 MS/s): that part shows the spectrum, the rest stays dark. The red
line is where the receiver is tuned.

Under it the **BATC band plan** (version 3):

- **Beacon** 10491.5 MHz (1500 kS DVB-S2 QPSK 4/5): too wide for this receiver.
- **Wide** W1-W3 at 10493.25, 10494.75 and 10496.25 MHz: 1000 and 1500 kS (1000 kS here).
- **Narrow** N1-N14, 10492.75 to 10499.25 MHz every 500 kHz: 500, 333 and 250 kS (N10-N14: 333
  and 250 kS only).
- **Very narrow** V1-V27, 10492.75 to 10499.25 MHz every 250 kHz: 125, 66 and 33 kS.

A green box holds a signal (at least 3 dB above the noise in the part the receiver sees), a blue
one is selected. Tap a box: its downlink and uplink frequency, the symbol rates the plan allows
there and its level. Choose the symbol rate, then:

- **Favourite** / **Remove favourite**: keeps the channel with this symbol rate in the row at the
  bottom. A tap on a favourite receives there. **+ Own channel** keeps the frequency and symbol
  rate the receiver uses now (tuned by hand). These are the **receive memory channels**: with any
  of them, the keys **&lt; Ch** / **Ch >** of the receive view step through them (whether anyone is on
  them or not); without any they go to the next occupied channel.
- Opened from the **transmit view** the row holds the **transmit memory channels**, apart from the
  receive ones: **TX memory** / **Remove TX memory** keeps the channel; a tap on one transmits there
  (on air: the transmitter stops and starts again on it); **+ Own channel** keeps the transmit
  channel now. The keys **&lt; Ch** / **Ch >** of the transmit view step through these only, also on
  air; without any they do nothing.

The tuning knob moves to the next channel of the same section.

- [Back to DATV](DATV)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
