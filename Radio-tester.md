Tests an FM/AM radio (handheld, mobile, repeater) like a service monitor: its transmitter
(power, frequency error, deviation, SINAD, distortion, CTCSS/DCS), its receiver (12 dB SINAD
sensitivity, S/N) or both at once, and audio equipment through the sound card. Readings with
a limit turn green (pass) or red (fail).

Modes (buttons at the top): **TX test**, **RX test**, **Duplex**, **AF**. The **RF OFF / RF
ON** key switches the test signal (RX test and Duplex only). RF is off when the screen opens
and after every mode change; the generator level is the one of the last time; transmitting must be
enabled in the settings; the TX timeout (default 180 s) applies.

- [Connections overview](Connections)

## On the screen: Radio tester

![On the screen: Radio tester](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_tester.png)

| No. | What | What it does |
|---|---|---|
| **1** | TX test | Measures the transmitter of your transceiver. |
| **2** | RX test | Measures its receiver; the Pluto transmits. |
| **3** | Duplex | Both at the same time. |
| **4** | AF | Audio only. |
| **5** | RF OFF / RF ON | Switches the test signal on. Grey when it is not used. |
| **6** | Values | Green = good, red = outside the limits. |
| **7** | DUT TX freq. | The transmit frequency of your transceiver. |
| **8** | System | Channel spacing: 12.5 or 25 kHz. |
| **9** | AF filter | Filters for the audio. |
| **10** | AF generator | A test tone on the sound card, for the microphone input. |
| **11** | Receiver | Gain and your attenuator. |
| **12** | Display | Scope or spectrum. |
| **13** | Limits | What counts as good. |

## TX test: the radio transmits

![Radio ANT - power attenuator 30-40 dB - Pluto RX. Optional test tone from the sound card into the MIC input.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_tx.png)

*Radio ANT - power attenuator 30-40 dB - Pluto RX. Optional test tone from the sound card into the MIC input.*

- **Never connect the radio's antenna output directly**: always a power attenuator 30-40 dB
  or a dummy load with a tap first. Enter the attenuation under **Receiver - Attenuator**.
- Optional: the AF generator on the sound card output into the radio's microphone input
  (modulation test).
- Keys: **DUT TX freq.**, **System**, **AF filter**, **AF generator**, **Receiver**,
  **Display**, **Limits**. The knob moves the DUT transmit frequency.

## RX test: the Pluto transmits

![Pluto TX - attenuator - radio ANT; radio speaker / headphone output - sound card input.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_rx.png)

*Pluto TX - attenuator - radio ANT; radio speaker / headphone output - sound card input.*

- Pluto **TX** through an attenuator to the radio's antenna input; the radio's speaker or
  headphone output to the **sound card input** (line in; mind the level).
- **Gen. level** sets the level at the radio (enter the external attenuator there); **12 dB
  SINAD search** lowers the level until the SINAD is 12 dB (never above the level you set);
  **Measure S/N** switches the modulation off for a moment.
- Keys: **DUT RX freq.**, **Gen. level**, **Modulation**, **12 dB SINAD**, **Measure S/N**,
  **Input filter**, **System**, **Display**, **Limits**. The knob moves the generator frequency.

## Duplex: both at once

![Radio ANT - power attenuator - resistive splitter; splitter - Pluto RX and Pluto TX (through 20 dB) - splitter.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_duplex.png)

*Radio ANT - power attenuator - resistive splitter; splitter - Pluto RX and Pluto TX (through 20 dB) - splitter.*

- For radios that transmit and receive at the same time (repeaters, cross-band): the radio's
  antenna port through a power attenuator to a resistive splitter; the splitter to the Pluto
  RX and, through an attenuator, from the Pluto TX. **Duplex offset** = radio TX - radio RX
  (default +600 kHz).
- Not possible on a half-duplex device (HackRF).

## AF: sound card only

![Sound card output - device under test - sound card input.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_af.png)

*Sound card output - device under test - sound card input.*

- The AF generator on the sound card output, the AF analyser on the input: level, frequency,
  SINAD, THD, S/N of an amplifier, filter or audio stage. Start at a low level.

## Submenus

- **System**: 12.5 kHz (2.5 kHz deviation), 25 kHz (5 kHz deviation, default), wide FM
  (75 kHz deviation).
- **Gen. level**: **Enter** (dBm at the radio), +10 / -10 / +1 / -1 dB, **Minimum**,
  **Attenuator** (between TX and radio, 0-150 dB, default 0), **Calibration** (carrier at
  maximum gain, default +5 dBm, shared with the signal generator).
- **Modulation**: FM 1 kHz 60 % of the system deviation (default), AM 1 kHz 30 %, CW;
  **Tone** 10 Hz - 10 kHz, **Depth** (AM), **Deviation** (FM, 0-150 %), **CTCSS** (60-260 Hz,
  0 = off), **DCS** (octal code, 0 = off).
- **AF filter** (radio transmitter) and **Input filter** (sound card): presets 300 Hz - 3 kHz
  and 50 Hz - 15 kHz, high-pass, low-pass, de-emphasis.
- **AF generator**: tone on/off, frequency 20 Hz - 15 kHz (default 1000 Hz), level -80 to 0
  dBFS (default -20), presets 400 Hz and 1000 Hz.
- **Receiver**: range auto, attenuator, calibration, demodulation AM/FM, speaker,
  hum & noise reference, knob step.
- **Limits**: power min/max, frequency error (2.5 ppm), deviation (100 %), SINAD (20 dB),
  THD (5 %), sensitivity (-113 dBm), hum & noise (-40 dB).
- **Display**: spectrum or scope of the audio.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
