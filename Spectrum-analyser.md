A swept spectrum analyser on the receiver: 801 points, span from 1 kHz up to the full range
of the device, resolution bandwidth 100 Hz - 100 kHz. It only receives; it never transmits.

## Connecting

![A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/rx_input.png)

*A low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.*

- Signal into the **RX** port. Never more than about 0 dBm (1 mW) at the Pluto RX.
- A transmitter always through a power attenuator (30-40 dB) or a dummy load with a tap, then
  an extra attenuator if needed.
- **ADC OVERLOAD** on the graph: the receiver is overdriven - raise the reference level, lower
  the gain or add attenuation.
- Levels: dBm = dBFS - RX gain + level offset. The offset (default -10 dB) is **not
  calibrated**: measure a known signal and correct it with **Level offset**. Add the external
  attenuation to the offset.

- [Connections overview](Connections)

## The screen

- Info line: reference level, dB/div, RBW and VBW (a * means auto), RX gain and sweep time.
- Graph: trace A (yellow) and trace B (cyan), up to 4 markers, measurement overlays and an
  optional spectrogram. Tap the graph to move the active marker.
- Bottom line: start, center / span and stop frequency.
- Tuning knob: moves the active marker; with no marker on it moves the centre frequency by
  the center step.
- The **Menu** column at the right: Frequency, Span, Amplitude, Bandwidth, Trace, Marker,
  Peak, Measure and Sweep. Each opens its keys; **Back** returns.
- The **?** in the title bar opens this page.

### On the screen: Spectrum analyser

![On the screen: Spectrum analyser](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_sa.png)

| No. | What | What it does |
|---|---|---|
| **1** | Tabs | Transceiver goes back to the radio; the others are the measuring instruments. |
| **2** | MENU | Settings and the other screens. |
| **3** | ? | Help of this instrument. |
| **4** | Info line | Reference level, scale, bandwidths, gain and sweep time. |
| **5** | Graph | Tap = move the active marker. The yellow warning means: raise the reference level or add attenuation. |
| **6** | Frequency | Center, start and stop. |
| **7** | Span | Width of the picture. |
| **8** | Amplitude | Reference level, scale and gain. Auto level is the quickest. |
| **9** | Bandwidth | RBW, VBW and detector. |
| **10** | Trace | Max hold, average, two traces. |
| **11** | Marker | Up to four markers. |
| **12** | Peak | Jumps to the highest signals. |
| **13** | Measure | Channel power, occupied bandwidth, ACPR. |
| **14** | Sweep | Single or continuous, spectrogram. |

## Frequency

- **Center**, **Start**, **Stop**: type the frequency. Default: the transceiver frequency
  +/- 500 kHz.
- **Center step**: knob step for the center frequency; 0 = auto (span / 10, default).

### On the screen: The keys under Frequency

![On the screen: The keys under Frequency](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_sa_freq.png)

| No. | What | What it does |
|---|---|---|
| **1** | Center | Tap and type the frequency of your signal. |
| **2** | Start and Stop | Or type both ends. |
| **3** | Center step | Step of the tuning knob. |
| **4** | Back | Back to the list of menus. |

## Span

- **Span**: type the span.
- **Full span**: the whole range of the device.
- **Previous span**, **Span x2**, **Span / 2**.

## Amplitude

- **Ref. level**: top of the graph, -150 to +30 dBm (default -60 dBm).
- **dB/div**: 10, 5, 2, 1 (default 10).
- **Auto level**: puts the reference level just above the highest point.
- **Auto gain on/off**: automatic RX gain keeps the reference level 6 dB under ADC full
  scale (default on).
- **Gain**: manual RX gain in dB (default 30 dB); switches auto gain off.
- **Level offset**: calibration, -100 to +100 dB (default -10 dB).

## Bandwidth

- **RBW**: Auto (default, about span / 100, at most 30 kHz), 100 Hz, 300 Hz, 1, 3, 10, 30,
  100 kHz.
- **VBW**: Auto (= RBW, default), RBW / 3, / 10, / 30, / 100.
- **Detector**: positive peak (default), negative peak, sample, average (RMS).

## Trace

- **Trace A/B**: chooses the trace to set up.
- Mode: clear/write, max hold, min hold, average, freeze, off (default A clear/write, B off).
- **Average count**: 1 to 1000 sweeps (default 10).

## Marker

- **Marker n (next)**: chooses marker 1-4.
- **Normal**, **Delta** (relative to the position and level of the marker when Delta was
  pressed), **Off**; **All off**.
- **Mkr -> Center**: the marker frequency becomes the center.
- **Noise marker on/off**: reads dBm/Hz. **Counter on/off**: interpolated peak frequency.

## Peak

- **Peak search**, **Next peak**, **Peak left**, **Peak right**.
- **Mkr -> Center**, **Mkr -> Ref. level**.
- **Peak table on/off**: the 5 highest peaks.

## Measure

- **Off**, **Channel power**, **Occupied BW (99 %)**, **ACPR** (adjacent channel power).
- **Channel BW** (default 100 kHz) and **Channel spacing** (ACPR, default 200 kHz).
- A measurement switches the detector to RMS; with another detector the reading is too high
  (a warning is shown).

## Sweep

- **Continuous** (default) / **Single**; **New sweep**; **Clear traces**.
- **Spectrogram on/off** (default off).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
