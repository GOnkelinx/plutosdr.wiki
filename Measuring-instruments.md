Besides the transceiver the program has six measuring instruments that use the same SDR:
spectrum analyser, signal generator (RF, and a function generator on the sound card),
network analyser (VNA), power meter, signal analyser (analogue and digital modulation) and
radio tester. Only one of them runs at a time; while an instrument runs the transceiver does
not receive or transmit.

## Opening an instrument

- On the transceiver screen: **MENU** and then one of the instruments.
- The program remembers the screen that was open: after a restart the same instrument (or
  DATV) opens again.

## The title bar

- **Instrument tabs**: **Transceiver** goes back to the radio; **Spectrum**, **Generator**,
  **VNA**, **Power**, **Sig.anal.** and **Tester** switch to another instrument. The active one
  is highlighted. Switching stops the instrument that was running (its RF output too).
- **Status text** (orange): short messages of the instrument, for example a refused
  transmission or a TX timeout. It disappears after about 8 seconds.
- **Clock**: local time (time zone from Station settings).
- **MENU**: the settings (audio, transmit permission, TX timeout, station, ...).
- **?**: opens the manual page of the instrument shown. On the Generator screen it follows
  the mode (**RF** or **Function (audio)**), on the Sig.anal. screen the **Mode** key (analogue
  or digital).

## Safety

- Instruments that transmit (signal generator, VNA, radio tester) open with RF **off**
  every time; each remembers its own level.
- Transmitting must be enabled in the settings (**MENU**); the TX timeout always applies
  and switches RF off.
- Never connect an antenna to a transmitting instrument: always a cable with an attenuator
  to the device under test. A transmitter under test goes into the RX port only through a
  power attenuator.
- The function generator (sound card) starts with both outputs off at -30 dBFS and asks
  before switching a headset on above -20 dBFS.

- [Connections](Connections)
- [Spectrum analyser](Spectrum-analyser)
- [Signal generator (RF)](Signal-generator)
- [Function generator (audio)](Function-generator)
- [Network analyser (VNA)](Network-analyser)
- [Power meter](Power-meter)
- [Signal analyser](Signal-analyser)
- [Digital modulation analyser](Digital-modulation-analyser)
- [Radio tester](Radio-tester)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
