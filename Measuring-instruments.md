Besides the transceiver the program has seven measuring instruments that use the same SDR:
spectrum analyser, signal generator (RF, and a function generator on the sound card),
network analyser (VNA), power meter, signal analyser (analogue and digital modulation),
radio tester and Wi-Fi scanner. Only one of them runs at a time; while an instrument runs the transceiver does
not receive or transmit.

## Opening an instrument

- On the transceiver screen: **MENU** and then one of the instruments.
- The program remembers the screen that was open: after a restart the same instrument (or
  DATV) opens again.

## The title bar

- **Name** of the instrument shown. Another instrument: **BACK** and then **MENU** on the main
  screen.
- **Status text** (orange): short messages of the instrument, for example a refused
  transmission or a TX timeout. It disappears after about 8 seconds.
- **Clock**: local time (time zone from Station settings).
- **BACK**: back to the main screen (the radio). It stops the instrument (its RF output too).
- **?**: opens the manual page of the instrument shown. On the Generator screen it follows
  the mode (**RF** or **Function (audio)**), on the Sig.anal. screen the **Mode** key (analogue
  or digital).

## Safety

- Instruments that transmit (signal generator, VNA, radio tester) open with RF **off**
  every time; each remembers its own level.
- Transmitting must be enabled in the settings (**MENU** of the main screen); the TX timeout always applies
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
- [Wi-Fi scanner](Wi-Fi-scanner)
- [Antenna analyser](Antenna-analyser)
- [EMI receiver](EMI-receiver)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
