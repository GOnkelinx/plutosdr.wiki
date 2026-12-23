Besides the transceiver the program has nine measuring instruments that use the same SDR:
spectrum analyser, signal generator (RF, and a function generator on the sound card),
network analyser (VNA), power meter, signal analyser (analogue and digital modulation),
radio tester, Wi-Fi scanner, antenna analyser and EMI receiver. Only one of them runs at a time;
while an instrument runs the transceiver does not receive or transmit.

## Opening an instrument

- On the transceiver screen: **MENU**; under **Measuring instruments** choose **Spectrum
  analyser**, **Signal generator**, **Network analyser (VNA)**, **Power meter**, **Signal
  analyser**, **Radio tester**, **Wi-Fi scanner**, **Antenna analyser** or **EMI receiver**.
- Each instrument has its own full screen. Its settings (frequencies, bandwidths, levels,
  calibrations) are remembered and come back the next time it opens.
- The tuning knob (Icom RC-28 or the mouse wheel) works on every instrument: what it changes is
  explained on the page of the instrument (usually the frequency or the marker).
- Numbers are typed on the [keypad](Keypad): type the digits, then press a unit key (Hz,
  kHz, MHz, dB, dBm, ...) to take the value; **Esc** closes it without a change. Values outside
  the allowed range are limited to it.
- The program remembers the screen that was open: after a restart the same instrument (or
  DATV) opens again.

## The title bar

- **Name** of the instrument shown. Another instrument: **BACK** and then **MENU** on the main
  screen.
- **Status text** (orange): short messages of the instrument, for example a refused
  transmission or a TX timeout. It disappears after about 8 seconds.
- **Clock**: local time (time zone and format from the Station settings). Tap it for the world
  clock; the instrument keeps running meanwhile.
- **BACK**: back to the main screen (the radio). It stops the instrument (its RF output too).
- **?**: opens the manual page of the instrument shown. On the Generator screen it follows
  the mode (**RF** or **Function (audio)**), on the Sig.anal. screen the **Mode** key (analogue
  or digital).

## Safety

- Instruments that transmit (signal generator, VNA, radio tester, antenna analyser) open with RF
  **off** every time; each remembers its own level (per kind of radio). The VNA and the antenna
  analyser only transmit while a sweep runs.
- The spectrum analyser, power meter, signal analyser, Wi-Fi scanner and EMI receiver only
  receive.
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
