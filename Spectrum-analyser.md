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
  optional spectrogram. Tap or drag on the graph to move the active marker (a marker that is
  off is switched on at that point). The marker readout (frequency and level, delta markers
  relative to their reference) is at the top right.
- **ADC OVERLOAD (raise ref. level)** in the graph: the receiver is overdriven. **Single:
  done** in the info line: a single sweep has finished.
- Bottom line: start, center / span and stop frequency.
- Tuning knob: moves the active marker; with no marker on it moves the centre frequency by
  the center step.
- The **Menu** column at the right: Frequency, Span, Amplitude, Bandwidth, Trace, Marker,
  Peak, Measure and Sweep. Each opens its keys; **Back** returns.
- The **?** in the title bar opens this page.
- All settings (frequencies, levels, bandwidths, trace modes, measurement, spectrogram) are
  remembered. A frozen trace starts again as clear/write when the screen opens.

### On the screen: Spectrum analyser

![On the screen: Spectrum analyser](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_sa.png)

| No. | What | What it does |
|---|---|---|
| **1** | Name | The instrument you are in. Other instruments: BACK, then MENU > Measuring instruments. |
| **2** | Clock | Tap = the world clock. |
| **3** | BACK | Back to the transceiver. |
| **4** | ? | Help of this instrument. |
| **5** | Info line | Reference level, scale, bandwidths, gain and sweep time. |
| **6** | Graph | Tap = move the active marker. The yellow warning means: raise the reference level or add attenuation. |
| **7** | Frequency | Center, start and stop. |
| **8** | Span | Width of the picture. |
| **9** | Amplitude | Reference level, scale and gain. Auto level is the quickest. |
| **10** | Bandwidth | RBW, VBW and detector. |
| **11** | Trace | Max hold, average, two traces. |
| **12** | Marker | Up to four markers. |
| **13** | Peak | Jumps to the highest signals. |
| **14** | Measure | Channel power, occupied bandwidth, ACPR. |
| **15** | Sweep | Single or continuous, spectrogram. |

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
- **Full span**: the whole range of the device: ADALM-Pluto 70 MHz - 6 GHz, LimeSDR 100 kHz -
  3.8 GHz, RTL-SDR 24 MHz - 1.766 GHz. The smallest span is 1 kHz.
- **Previous span** (back to the span before the last **Full span** or **Previous span**),
  **Span x2**, **Span / 2** (around the same center).

## Amplitude

- **Ref. level**: top of the graph, -150 to +30 dBm (default -60 dBm).
- **dB/div**: 10, 5, 2, 1 (default 10).
- **Auto level**: puts the reference level just above the highest point.
- **Auto gain on/off** (the key shows the gain in use): automatic RX gain keeps the reference level 6 dB under ADC full
  scale (default on).
- **Gain**: manual RX gain in dB (default 30 dB); switches auto gain off.
- **Level offset**: calibration, -100 to +100 dB (default -10 dB).

## Bandwidth

- **RBW**: Auto (default, about span / 100, at most 30 kHz), 100 Hz, 300 Hz, 1, 3, 10, 30,
  100 kHz.
- **VBW**: Auto (= RBW, default), RBW / 3, / 10, / 30, / 100.
- **Detector**: positive peak (default), negative peak, sample, average (RMS).

## Trace

- **Trace A (swap A/B)**: chooses the trace to set up; tap again for the other one.
- Mode of that trace: **Clear/write**, **Max hold**, **Min hold**, **Average**, **Freeze**
  (keeps the last sweep), **Off** (default A clear/write, B off). The key of the active mode is
  lit.
- **Average count**: 1 to 1000 sweeps (default 10).

## Marker

- **Marker n (next)**: chooses marker 1-4.
- **Normal**, **Delta** (relative to the position and level of the marker when Delta was
  pressed), **Off**; **All off**.
- **Mkr -> Center**: the marker frequency becomes the center.
- A new marker starts at the center, on the trace being set up.
- **Noise marker on/off**: reads dBm/Hz. **Counter on/off**: interpolated peak frequency.

## Peak

- **Peak search** (highest point of the trace), **Next peak** (the next lower peak),
  **Peak left**, **Peak right** (the nearest peak on that side). They switch the active marker on
  when it is off.
- **Mkr -> Center**, **Mkr -> Ref. level**.
- **Peak table on/off**: the 5 highest peaks.

## Measure

- **Off**, **Channel power**, **Occupied BW (99 %)**, **ACPR** (adjacent channel power).
- **Channel BW** (default 100 kHz, at least 100 Hz) and **Channel spacing** (ACPR, default
  200 kHz).
- The result is drawn on the graph: **Channel power** shades the channel around the center
  and gives its power; **Occupied BW** marks the band that holds 99 % of the power, with its
  **Total** power and **center**; **ACPR** gives the **Channel** power and the **Lower** and
  **Upper** adjacent channels relative to it.
- A measurement switches the detector to RMS; with another detector the reading is too high
  (a warning is shown).

### On the screen: Measure > ACPR

![On the screen: Measure > ACPR](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_sa_acpr.png)

| No. | What | What it does |
|---|---|---|
| **1** | Channels | Green = the main channel, red = the channels next to it. |
| **2** | Result | Power of the channel and of the lower and upper channels relative to it. |

## Sweep

- **Continuous** (default) / **Single** (one sweep, then it stops; **Single** starts it).
- **New sweep**: starts the sweep again from the left; **Clear traces**: empties max/min hold
  and averages.
- **Spectrogram on/off** (default off): a waterfall of the last sweeps under the graph.



### On the screen: Sweep > Spectrogram

![On the screen: Sweep > Spectrogram](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_sa_spectro.png)

| No. | What | What it does |
|---|---|---|
| **1** | Spectrogram | The spectrum over time, like a waterfall: new lines at the top. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
