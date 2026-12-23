Generates a test signal on the **TX** port: CW, AM, FM, PM, FSK, pulse, two-tone, sweep or
noise, from the lowest frequency of the device up to 6 GHz (Pluto) and, with harmonics, up to
18 GHz. RF is off every time the screen opens, the level is the one of the last time; transmitting
must be enabled in the settings; the TX timeout applies (the RF button shows the time left).
The mode bar at the top chooses **RF** (this page) or **Function (audio)**, the function
generator on the sound card; the choice is remembered.

- [Function generator (audio)](Function-generator)

## Connecting

![Pluto TX - attenuator - receiver under test (or spectrum analyser, filter...).](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/gen_output.png)

*Pluto TX - attenuator - receiver under test (or spectrum analyser, filter...).*

- Pluto **TX** through an attenuator to the device under test. The attenuator gives low,
  well-known levels (receiver sensitivity tests) and protects the device. The RX port is not
  used.
- Never connect an antenna for tests: the generator is a transmitter.
- The level shown is an estimate: carrier at maximum gain = **CAL** (default +5 dBm), minus
  the gain below maximum. Measure the output once with a power meter and enter it under
  **CAL**; subtract your external attenuator yourself.

- [Connections overview](Connections)

## Controls

- **Frequency** (tap the large value): default 100 MHz. A frequency outside the range of the
  device is limited, with **Frequency out of range** in the title bar. **Step** (tap the key to
  go to the next step): 1 Hz ... 100 MHz (default 1 kHz) for the tuning knob.
- The line under the frequency shows where the transmitter's LO is (**LO ... (+200 kHz)**: the
  signal is made 200 kHz beside the LO, so LO leakage stays outside it), **Sweep to ...** in
  the SWEEP mode, or **Harm. x2/x3 of ...** above 6 GHz.
- **Level** (tap): level in dBm (estimated); **-10 / -1 / +1 / +10** dB buttons; **CAL**:
  carrier at maximum gain, -100 to +40 dBm (default +5 dBm, shared with the radio tester).
- The line under the level: what the level means for the modulation (**carrier** for AM,
  **per tone** for 2-TONE, **average** for NOISE, **peak** for PULSE, otherwise **estimated**),
  the TX gain and its range. The level is remembered per kind of radio.
- **RF OFF / RF ON**: switches the output (shows the TX time left while on). On a radio that
  cannot transmit (RTL-SDR) the key says **NO TRANSMITTER** and is grey. When transmitting is
  not enabled the engine refuses and the title bar says why.
- Modulation: **CW** (default), **AM** (waveform, modulation frequency 1 Hz - 100 kHz, depth
  0-100 %, default 1 kHz / 50 %), **FM** (deviation up to 100 kHz, default 5 kHz), **PM**
  (phase deviation up to 10 rad), **FSK** (2- or 4-FSK, shift, symbol rate 1 Bd - 100 kBd,
  data 1010 / PRBS9 / text), **PULSE** (period 2 us - 100 s, pulse width), **2-TONE** (tone
  spacing 10 Hz - 200 kHz, level per tone), **SWEEP** (start, stop, step 0 = linear, sweep
  time or time per step), **NOISE** (about 2 MHz wide). Tap a parameter field to change it.

### On the screen: Signal generator

![On the screen: Signal generator](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_gen.png)

| No. | What | What it does |
|---|---|---|
| **1** | RF | This generator, on the TX connector. |
| **2** | Function (audio) | The function generator on the sound card. |
| **3** | Frequency | Tap to type it. |
| **4** | Step | Step of the tuning knob. |
| **5** | Level | Tap to type the level in dBm. |
| **6** | -10 -1 +1 +10 | Changes the level in dB. |
| **7** | CAL | Correct the level once with a power meter. |
| **8** | RF OFF / RF ON | Switches the signal on and off. Always off when you open this screen. |
| **9** | Modulation | None (CW), AM, FM, PM, FSK, pulse, two tones, sweep or noise. |

### On the screen: With FM chosen

![On the screen: With FM chosen](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_gen_fm.png)

| No. | What | What it does |
|---|---|---|
| **1** | Waveform | Sine, square, triangle... |
| **2** | Mod. frequency | The tone that modulates the carrier. |
| **3** | Deviation | How far the frequency swings. |
| **4** | Preview | What the modulation looks like. |

## Parameters and preview

Under the modulation keys a short description of the chosen modulation, its parameter fields
and at the right a preview of the modulation (for example **Envelope, 2 x 1 kHz**: the envelope
over two periods; FM/PM/FSK/SWEEP show the frequency or phase over time).

- **Waveform** (AM, FM, PM; tap to go to the next one): **Sine**, **Square**, **Triangle**.
- **Mod. frequency** (default 1 kHz), **Modulation depth** (AM, default 50 %), **Deviation**
  (FM, default 5 kHz), **Phase deviation** (PM, default 1 rad).
- FSK: **Levels** (tap: 2-FSK or 4-FSK), **Shift** (2-FSK, distance between the two tones) or
  **Tone spacing** (4-FSK), default 1 kHz; **Symbol rate** (default 300 Bd); **Data** (tap:
  **1010...**, **PRBS9** (default, pseudo-random) or **Text**); with Text a field **Text (ASCII
  8N1)** that opens a keyboard (**FSK text (ASCII, repeated)**, default "CQ CQ TEST").
- PULSE: **Period** (default 1 ms) and **Pulse width** (default 0.25 ms, with the duty cycle in %).
- 2-TONE: **Tone spacing** (default 1 kHz), the two tones lie symmetrically around the frequency.
- SWEEP: **Start** and **Stop** (default 99.5 - 100.5 MHz), **Step** (0 = **linear**, a
  continuous sweep in **Sweep time**, default 1 s; with a step it jumps in steps and waits **Time
  per step**, default 50 ms). In SWEEP the large frequency shows the frequency now; tapping it
  says to set start and stop in the parameters.

All parameters, the modulation, the frequency, the step and **CAL** are remembered; RF never
is (it is always off when the screen opens).

## Above 6 GHz: harmonics

Above the transmitter's own range (6 GHz on the Pluto, 3.8 GHz on the LimeSDR) the generator
uses the **2nd or 3rd harmonic** of the transmitter, up to 18 GHz. The transmitter then runs
at f/2 or f/3; FM deviation, FSK shift, two-tone spacing and sweeps are divided as well, so
they are right on the harmonic.

- The level of the harmonic is unknown and much lower than the fundamental: the level
  shows **? dBm**, with the fundamental's level below it.
- The fundamental and the other harmonics are on the same output with much more power:
  use a high-pass filter and never connect an antenna.
- AM depth and pulse shape are not exact on a harmonic.
- An orange bar warns while the output is a harmonic, and **RF ON** asks for confirmation
  every time (**Cancel** / **RF ON**; its **?** opens this section).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
