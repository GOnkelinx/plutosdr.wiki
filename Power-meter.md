Measures the channel power in a bandwidth around a frequency, plus the peak envelope power
(PEP) and crest factor of everything the receiver sees. It only receives.

## Connecting

![A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/rx_input.png)

*A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.*

- Signal into the **RX** port, never more than about 0 dBm at the Pluto RX.
- A transmitter: power attenuator 30-40 dB (or a dummy load with a tap), and enter that
  attenuation under **Correction - Attenuator/coupler**: the meter then shows the power of the
  transmitter itself.
- **OVERLOAD** (ADC above -3 dBFS): add attenuation or lower the range. PEP and crest are
  measured over the whole receive band: strong signals next to the channel count too.
- dBm = dBFS - RX gain + calibration + external attenuation. The calibration starts at
  -10 dB and is **not calibrated**: correct it with a known level.

- [Connections overview](Connections)

## The screen

- The large value in the chosen unit, the other units below it; min, max, number of
  readings, PEP and crest; a 50 dB bar with min/max marks; the history of the last 30 s.
- Info line: frequency and bandwidth (**(spans DC)** when the channel lies across the centre
  of the receiver, where DC/LO leakage can add a little), and at the right **Range auto** or
  **Range manual** with the RX gain and the ADC peak in dBFS.
- State line: REL (relative), averaging n/N, correction in dB; **OVERLOAD** or **measuring...**
  when there is no reading yet. The tuning knob changes the frequency by the knob step.
- All settings are remembered (REL too).

### On the screen: Power meter

![On the screen: Power meter](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_power.png)

| No. | What | What it does |
|---|---|---|
| **1** | Reading | The power, also in watt and dBuV, with minimum, maximum and peak. |
| **2** | Frequency | Type the frequency to measure. |
| **3** | Bandwidth | As wide as the signal, not more. |
| **4** | Unit | dBm, watt or dBuV. |
| **5** | REL | The present value becomes 0 dB. |
| **6** | Average | More = calmer, slower. |
| **7** | Min/Max reset | Starts them again. |
| **8** | Range | Automatic or a fixed gain. |
| **9** | Correction | Enter your attenuator here, so that the reading is right. |
| **10** | Knob step | Step of the tuning knob. |

## Keys

- **Frequency**: measurement frequency (default: the transceiver frequency).
- **Bandwidth**: 1, 10, 30, 100 (default), 300 kHz, 1 MHz, 1.6 MHz (wideband), or **Enter**
  (1 kHz - 1.6 MHz).
- **Unit**: dBm (default), Watt, dBuV (50 ohm).
- **REL**: the current value becomes the 0 dB reference (the key shows it); press again to
  switch it off. Without a reading yet: **REL: no reading yet**.
- **Average Nx**: average of N readings, 1 to 1000 (default 10); one reading takes at least
  0.1 s, the key shows the resulting time.
- **Min/Max reset**: starts the average, min, max and the history again.
- **Range**: **Automatic** (default: keeps the ADC peak between -30 and -6 dBFS) or
  **Manual** gain (default 30 dB) with **Gain +10 dB / -10 dB**.
- **Correction**: **Attenuator/coupler** (external attenuation in dB, added to the reading,
  default 0), **Calibration** (receiver level correction; until you set it, it starts at the
  spectrum analyser's **Level offset**; the signal analyser and the radio tester use the same
  value), **No attenuator** (sets the attenuation to 0).
- **Knob step**: default 100 kHz.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
