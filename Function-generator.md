A two-channel function and arbitrary waveform generator on the **sound card**, laid out like
a bench function generator: sine, square, ramp, pulse, noise, DC, harmonics, arbitrary
waveforms, two tones (DTMF) and a sync output, with modulation, sweep and burst, plus a
frequency counter on the sound card input. It does not use the SDR and never transmits.

Open it on the **Generator** screen with the mode bar at the top: **RF** is the RF signal
generator, **Function (audio)** this one. The choice is remembered.

## Connecting

- CH1 is the left channel of the sound card output, CH2 the right one. A mono device (for
  example a USB headset) only has CH1; the top line then says **MONO (CH1 only)**.
- Most sound cards are AC coupled: DC and offsets do not reach the output (a warning is
  shown when they are used).
- The highest frequency is 0.45 x the sample rate (about 21 kHz at 48 kHz, 86 kHz at
  192 kHz). The top line shows the device, the rate, the highest frequency and the output
  voltage at 0 dBFS.
- Voltages are estimates (2 Vpp at full scale) until you calibrate them with **Utility -
  Calibrate**.
- The counter uses the audio input chosen as microphone (MENU - Transmit).

## Safety

- Both outputs are **OFF** every time the screen opens and the amplitude is at most -30 dBFS.
- When the output device looks like a headset (headset, headphone, Bluetooth, ...) and the
  level is above -20 dBFS, **OUTPUT** first asks for confirmation (**Warning: loud output**):
  take the headset off your ears or lower the amplitude, then press **Switch on** or
  **Cancel**.
- Recalling a preset or the default setup always switches both outputs off.

## The screen

- Top line: sound card, sample rate, mono/stereo, highest frequency and calibration; a
  warning when DC or an offset is used.
- Preview of both channels (CH1 yellow, CH2 cyan).
- The **CH1** and **CH2** panels: tap a panel to select that channel (its soft keys appear at
  the right); **OUTPUT ON / OFF** switches the channel.
- The counter reading below the panels, only while the counter is on.
- Tuning knob: changes the frequency of the selected channel (in steps of about 1 % of the
  value).
- Values are typed on the keypad; frequencies are limited to the highest frequency.

### On the screen: Function generator

![On the screen: Function generator](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_fgen.png)

| No. | What | What it does |
|---|---|---|
| **1** | RF | Back to the RF generator. |
| **2** | Preview | The waveform of the chosen channel. |
| **3** | CH1 | Tap = the keys at the right are for channel 1 (left). |
| **4** | CH2 | The same for channel 2 (right). |
| **5** | OUTPUT OFF / ON | Switches this channel on. Start at a low level with a headset. |
| **6** | Wave | The waveform. |
| **7** | Freq / Period | Type one of them. |
| **8** | Ampl | The level. |
| **9** | Offset and Phase | Direct voltage and the shift between the channels. |
| **10** | Mode | Continuous, modulation, sweep or burst. |
| **11** | Utility... | Copy a channel, coupling and calibration. |
| **12** | Counter | Frequency counter on the microphone input. |

## Main keys

- **Wave**: Sine, Square, Ramp, Pulse, Noise, DC, Harmonic, Arb, Two tones, Sync (the sync
  output of the other channel).
- **Freq** / **Period**: the frequency, or the same as a period.
- **Ampl**: the amplitude in the chosen unit (Vpp, Vrms, dBV, dBm (600 ohm), dBFS).
- **Offset** (DC level for the DC wave).
- **Phase**: start phase in degrees.
- Per waveform: **Duty** (square), **Symmetry** (ramp), **Pulse...** (duty, width, leading
  and trailing edge 10-90 %, 0 = fastest), **BW** (noise: **Full band** or **Band-limited**
  with a bandwidth), **Harmonics...**, **Arb:** (choose a built-in waveform or a CSV file),
  **Tones...**.
- **Mode**: **Continuous**, **Modulation**, **Sweep** or **Burst**.
- **Utility...** and **Counter**.

## Harmonics, arbitrary waveforms, two tones

- **Harmonics**: **Order** (highest harmonic 2-8), **Type** (Even, Odd, All, User), the
  selected **Harmonic #n** with its amplitude (in % of the fundamental) and phase; with type
  User each harmonic can be switched on or off. **Fund.** shows the level of the fundamental.
- **Arb**: Sinc, Gauss, Lorentz, exponential rise/fall, haversine, rectified sine, stairs,
  trapezoid, cardiac, damped oscillation, CW pulse, chirp, AM and FM signal, phase cut,
  logarithm, and your own waveforms: `*.csv` files in the configuration folder (one value per
  line, or the last column; lines starting with # are skipped; at most 65536 points; values
  outside -1..1 are scaled).
- **Two tones**: **Tone 2** frequency and **Level 2** (ratio to tone 1); **DTMF digit...**
  sets both tones of a DTMF key.

## Modulation

- **Type**: AM, FM, PM, ASK, FSK, PSK, PWM (only with Pulse; a pulse can only be pulse-width
  modulated), SUM (adds a waveform).
- **Source**: **Internal** or the other channel.
- **Shape** (internal, not for keyed types): sine, square, triangle, up/down ramp, noise, arb.
- **Mod. freq** (or **Rate** for ASK/FSK/PSK).
- **Depth** and **DSSC** (AM, 0-120 %), **Dev.** (FM in Hz, PM in degrees), **ASK** (keyed
  amplitude), **Hop** (FSK hop frequency), **Phase** (PSK), **Duty dev.** (PWM), **Sum**
  (added waveform in % of the carrier); **Polarity** Pos/Neg for keyed types.

## Sweep

- **Type**: Linear, Log, Step. **Start** / **Stop**, or **Center** / **Span** (negative =
  downwards) with **Show center / span**.
- **Time** (sweep time, 1 ms - 500 s) and **Return** (return time).
- **More...**: **Start hold**, **Stop hold**, **Steps** (Step type, 2-1024), **Marker** on/off
  with its frequency **Mark** (the sync output falls there), **Trigger** Internal / Manual
  with a **TRIGGER** key.

## Burst

- **Type**: **N cycles**, **Infinite**, **Gated**.
- **Cycles** per burst, **Trigger** Internal / Manual, **Period** (internal trigger),
  **Delay**, **Start** phase, **TRIGGER** (manual).
- **More...**: **Idle** level between bursts (Center, First point, Top, Bottom), **Gate
  period**, **Gate open** (part of the period) and **Gate pol.** for the gated type (the gate
  is an internal timer).

## Utility

- **Invert** the channel; **Limit**: highest peak voltage of the output.
- **Unit**: Vpp, Vrms, dBV, dBm (600 ohm), dBFS.
- **Calibrate...**: with a sine on the selected channel, measure the output with a scope or
  meter and type the measured Vpp (0 = forget the calibration). Stored per sound card.
- **Copy CH1 > CH2** (or the other way), **Coupling...** (frequency, amplitude and phase of
  CH2 follow CH1 with an offset or a ratio), **Track** (CH2 is a copy of CH1), **Align phase**.
- **More...**: **Rate** (auto, 44.1, 48, 96 or 192 kHz), **Presets...** (**Save** / **Recall**
  1-4), **Default setup**, **Input cal** (input Vpp at full scale for the counter).

## Counter

- **Counter** on/off, **Measure**: Frequency, Period, Duty cycle, +Width, -Width.
- **Gate**: 0.1, 1 or 10 s. **Level** (trigger level) or **Auto level**, **Sens.**
  (hysteresis), **Input**: AC, DC, AC + HF rej., DC + HF rej.
- **Statistics** on/off and **Clear stats**.

- [Signal generator (RF)](Signal-generator)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
