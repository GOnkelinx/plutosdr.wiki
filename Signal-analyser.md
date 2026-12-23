Analyses one signal: power, frequency error, occupied bandwidth and the modulation (AM, FM or
PM: peak, peak-peak and RMS deviation, modulation frequency, SINAD, THD). It only receives.
The first key, **Mode**, switches between **Analog** (this page) and **Digital**, the digital
modulation analyser; the choice is remembered.

- [Digital modulation analyser](Digital-modulation-analyser)

## Connecting

![A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/rx_input.png)

*A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.*

- Like the power meter: the signal into the **RX** port, a transmitter always through a power
  attenuator or dummy load with a tap; enter the attenuation under **Level - Attenuator**.
- The receiver is tuned at least 100 kHz away from the signal (no DC/LO leakage in the
  channel). **OVERLOAD**: add attenuation.

- [Connections overview](Connections)

## The screen

- First row of tiles: power (dBm and uV), frequency error (Hz and ppm), modulation frequency
  (with SINAD and THD), occupied bandwidth 99 % (with the carrier frequency).
- Second row: deviation pk+, pk-, 1/2 pk-pk and RMS (FM in kHz, AM in %, PM in rad).
- Info line: frequency, IF bandwidth, demodulator and AF filters (with **de-emph.**); at the
  right the range (**auto** / **manual** gain), **avg. n/N** while averaging, **OVERLOAD** or
  **measuring...**.
- Chart: **Scope (demodulated)** (triggered waveform), **Modulation spectrum** (spectrum of the
  demodulated audio) or **IF spectrum (channel)**. The tuning knob changes the frequency by the
  knob step.
- All settings are remembered.

### On the screen: Signal analyser

![On the screen: Signal analyser](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_siga.png)

| No. | What | What it does |
|---|---|---|
| **1** | Values | Power, frequency error, modulation and deviation. |
| **2** | Chart | Scope or spectrum. |
| **3** | Mode | Analog or Digital. |
| **4** | Frequency | Type it. |
| **5** | IF bandwidth | 25 kHz for an FM transceiver. |
| **6** | Demodulation | AM, FM or PM. |
| **7** | AF filter | Filters for the audio. |
| **8** | View | Scope, modulation spectrum or IF spectrum. |
| **9** | Time base | Time per screen. |
| **10** | Averaging | For calmer values. |
| **11** | Level | Gain and your attenuator. |

### On the screen: View: modulation spectrum

![On the screen: View: modulation spectrum](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_siga_mod.png)

| No. | What | What it does |
|---|---|---|
| **1** | Readings | Power, frequency error, modulation frequency, occupied bandwidth, deviation (FM). |
| **2** | Modulation spectrum | The spectrum of the demodulated sound. |
| **3** | View | Scope, modulation spectrum or IF spectrum. |

## Keys

- **Mode**: **Analog** (this page) or **Digital** ([digital modulation analyser](Digital-modulation-analyser)).
- **Frequency**: default the transceiver frequency.
- **IF bandwidth**: 6.25, 12.5, 25 (default), 50, 100, 200 kHz, or **Enter** (1-200 kHz).
- **Demodulation**: AM, FM (default), PM; tap for the next one.
- **AF filter**: presets 300 Hz - 3 kHz (default) and 50 Hz - 15 kHz; **High-pass** off / 50 /
  300 Hz; **Low-pass** off / 3 / 15 kHz; **De-emphasis** off (default) / 750 / 50 / 75 us.
  The two presets set high-pass and low-pass together; **High-pass**, **Low-pass** and
  **De-emphasis** go to the next value on every tap.
- **View**: scope (default), mod. spectrum, IF spectrum; tap for the next one.
- **Time base**: 12.5 (default), 25, 50, 100 ms per screen; tap for the next one.
- **Averaging**: the tile values are averaged over N readings (1 = off, default, up to 1000).
- **Level** (sub-menu):
  - **Range auto** (default on), **Gain +10 dB** / **Gain -10 dB** (manual gain).
  - **Attenuator** (external attenuation, added to the reading), **Calibration** (shared with
    the power meter).
  - **Loudspeaker** on/off: the demodulated audio on the sound card (default off).
  - **Knob step**: default 12.5 kHz.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
