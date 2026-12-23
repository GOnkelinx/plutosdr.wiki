The **Digital** mode of the signal analyser: measures the quality of a digitally modulated
signal like the modulation analysis option of a bench analyser. Formats ASK, FSK, MSK, PSK and
QAM; symbol rate 100 Bd - 512 kBd. It recovers carrier and symbol timing and compares the
signal with an ideal reference. It only receives.

Open it on the **Sig.anal.** screen with the first key, **Mode**: **Analog** switches to
**Digital** and back. The choice is remembered.

Without a radio (the demo source) there is a QPSK station at **144.350 MHz**, 10 kBd, RRC 0.35: set
**Frequency** to 144.35 MHz and leave the other keys at their defaults to see a clean constellation.

## On the screen: Digital modulation analyser (the demo's QPSK station, 10 kBd, at 144.35 MHz)

![On the screen: Digital modulation analyser (the demo's QPSK station, 10 kBd, at 144.35 MHz)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_dma.png)

| No. | What | What it does |
|---|---|---|
| **1** | Constellation | Points close to the red crosses = a good signal. |
| **2** | Values | EVM, frequency error, imbalance, signal-to-noise. |
| **3** | Mode | Back to Analog. |
| **4** | Frequency | Type it. |
| **5** | Format | ASK, FSK, MSK, PSK or QAM: it must match the signal. |
| **6** | Symbol rate | It must match the signal too. |
| **7** | Filters | The filter of the signal. |
| **8** | Length | Number of symbols measured. |
| **9** | View | Constellation, eye, spectrum... |
| **10** | Level | Gain and attenuator. |
| **11** | Trigger / avg. | Free running or on a signal, and averaging. |

## On the screen: View I eye

![On the screen: View I eye](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_dma_eye.png)

| No. | What | What it does |
|---|---|---|
| **1** | Eye | The I signal over two symbols, all symbols on top of each other: a wide open eye in the middle = little noise and no intersymbol interference. |

## Connecting

![A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/rx_input.png)

*A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.*

- Like the analogue mode: the signal into the **RX** port, a transmitter always through a
  power attenuator or a dummy load with a tap; enter the attenuation under **Level -
  Attenuator**. **OVERLOAD** in the info line: add attenuation or lower the gain.
- Frequency, attenuator, calibration, range and knob step are shared with the analogue mode.
- No cellular signalling (call set-up of GSM, WCDMA, ...): only the modulation is measured.

- [Connections overview](Connections)

## The screen

- Info line: frequency, format, symbol rate, measurement / reference filter and alpha; at the
  right the range (auto/manual gain), the ADC level and **OVERLOAD**.
- Plot (left) and result list (right). The results depend on the format: power, carrier
  frequency and frequency error, EVM rms/peak, magnitude and phase error, SNR (MER), rho, IQ
  origin offset, gain imbalance and quadrature error (PSK/QAM); FSK error, deviation and
  zero-crossing error (FSK/MSK); ASK error and depth (ASK). The foot shows the capture rate,
  decimation and averaging.
- **No signal**, **Measuring...**, **Waiting for the RF burst trigger...** or **No result**
  (capture too short or no symbols found) appear instead of the results.
- Tuning knob: changes the frequency by the knob step.
- Note: with QAM and PSK the sign of the IQ imbalance values has a 90 degree ambiguity.

## Keys

- **Mode**: back to the analogue signal analyser.
- **Frequency**: default the frequency of the analogue mode.
- **Format**: the families **PSK** (BPSK, QPSK, OQPSK, 8PSK, DBPSK, DQPSK, pi/4-DQPSK, D8PSK,
  pi/8-D8PSK), **QAM** (16 to 256QAM), **FSK** (2, 4, 8, 16FSK), **MSK / GMSK**, **ASK** (2ASK,
  4ASK), and **Standards**: GSM, TETRA, PHS, NADC, PDC, DMR / dPMR, P25 C4FM, M17, D-STAR
  (sets format, symbol rate, filters and deviation). Default QPSK. A family key opens the
  formats of that family; choosing one from another family also sets the usual filters of that
  format and the first view of its family.
- **Symbol rate**: 100 Bd - 512 kBd (default 10 kBd).
- **Filters** (the key shows measurement filter / reference filter and alpha):
  **Meas. filter** and **Ref. filter** (tap for the next one: Off, RRC, RC, Gaussian, Half sine),
  **Alpha / BT** (0.05 - 1), **Nominal deviation** (FSK; 0 = auto), **Equalizer** on/off
  (linear formats), **Defaults** (the usual filters of the format).
- **Length**: measurement length 16 - 4096 symbols (default 128).
- **View** (only the views of the current family are offered): PSK/QAM: constellation, I/Q vector, I eye, Q eye, I/Q vs time, EVM vs time,
  magnitude error, phase error, spectrum, symbol table. FSK: frequency vs time, frequency eye,
  FSK error, I/Q vector, spectrum, symbol table. MSK: constellation, vector, I eye, frequency,
  frequency eye, EVM, phase error, FSK error, spectrum, symbols. ASK: amplitude vs time,
  amplitude eye, ASK error, vector, spectrum, symbols.
- **Level**: **Range auto** (default), **Gain +10 / -10 dB**, **Attenuator** (external
  attenuation, added), **Calibration** (shared with the power meter).
- **Trigger / avg.**: **Free run** (default) or **RF burst** (a capture starts when the
  channel power rises above **Burst level**, default -60 dBm); **Averaging** over 1 (off) to
  1000 captures; **Restart** (throws the current capture and the average away and starts
  again).
- **Knob step**: the step of the tuning knob.
- All settings are remembered.

- [Signal analyser (analogue)](Signal-analyser)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
