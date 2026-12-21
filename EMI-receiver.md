The EMI receiver is a **pre-compliance** measuring receiver for interference, like the EMI mode
of a bench spectrum analyser. It scans a range with the **CISPR 16** bandwidths and detectors,
draws a **limit line** (EN 55032 / CISPR 32) and measures the strongest signals again with the
**quasi-peak** detector (final measurement). It only receives.

- The levels are **not calibrated**: dBm = dBFS - RX gain + level offset, as in the
  [spectrum analyser](Spectrum-analyser). Compare the radio with a calibrated signal generator once
  and type the difference as **Level offset**. 0 dBm = 107 dBuV (50 ohm).
- It is a pre-compliance tool: it shows which frequencies to look at and whether a change helps.
  A test house measures with calibrated equipment, a LISN (conducted) or a measuring antenna on an
  open area test site (radiated).
- The ADALM-Pluto starts at 70 MHz: conducted emissions (0.15-30 MHz, CISPR band B) need a radio
  that reaches HF, such as a LimeSDR. Radiated emissions (30-1000 MHz, band C/D) above 70 MHz work
  with every radio.
- The widest bandwidth is 120 kHz: 1 MHz (band E, above 1 GHz) does not fit in the 2.048 MS/s
  of the radio.

## Screen

- **Info line**: bandwidth, step, dwell per step, RX gain, progress of the scan and the time of
  the last one. "looks at n%" when the computer is too slow to analyse every sample (a short
  single pulse can then be missed in the scan, never in the final measurement). "ADC OVERLOAD":
  the signal is too strong; lower the gain or raise the reference level.
- **Graph**: up to three traces (yellow, cyan, pink), each with its own detector; the limit line
  (red) and the margin below it (orange). Wide scans have a logarithmic frequency axis.
- **Marker**: tap the graph (it takes the highest point nearby) or turn the knob. Its readout
  shows every trace and the limit at that frequency.
- **Signal list** (under the graph, up to 10 frequencies): the final measurement with peak (PK),
  quasi-peak (QP) and average (AV), the limit, the margin and the verdict: **pass** (green),
  **near** (within the margin, orange), **FAIL** (above the limit, red). The verdict uses the
  detector of the limit line.

## Keys

- **Start scan / Stop scan**; **New scan** clears the traces and starts again.
- **Frequency...**: **Start**, **Stop**, **CISPR band** (range and bandwidth together), **Step**
  (auto = bandwidth / 2.5), **Dwell** per step (10 ms is enough for peak and average), **Single
  scan** / **Continuous**.
- **RBW / detector...**: **RBW** 200 Hz (band A), 9 kHz (band B) or 120 kHz (band C/D);
  **Trace 1-3**: Peak, Quasi-peak, Average, RMS or Off; **Max hold** (keeps the highest value of
  every scan) or **Clear/write**; **Final meas.**: time per frequency (1 s or more for
  quasi-peak).
- **Level...**: unit **dBuV** / **dBm**, **Ref. level** (top of the graph; with auto gain also the
  level the gain is set for), **Range**, **Auto gain** / **Manual gain**, **Level offset**,
  **Corrections...** (see [below](#corrections)).
- **Limit...**: **Limit line** (off, EN 55032 class A/B conducted QP/AV, radiated 3 m / 10 m QP,
  above 1 GHz peak/average, or an own line; default EN 55032 B radiated 3 m), **Own line**, **Margin**
  (default 6 dB). A line for another range than the scan (the conducted lines are for 0.15-30 MHz,
  below the ADALM-Pluto) is not drawn: the graph says so.
- **Peaks to list + measure**: puts the highest peaks (nearest to the limit first) in the signal
  list and measures them. **Marker to list + measure**: the marker frequency. **Clear list**.

## Detectors

- **Peak**: the highest value of the envelope. Fast; always at least as high as quasi-peak.
- **Quasi-peak** (CISPR 16-1-1): weighs pulses by how often they come, like the annoyance of
  clicks on a radio. Needs about 1 s per frequency, so it is used in the final measurement (or in
  the scan with a dwell of 1 s or more). Checked against the pulse response table of the standard
  (bands B and C/D within the tolerances). In a scan with a short dwell (10 ms) the detector starts
  at the level of the signal: a steady carrier reads right, sparse pulses read too low; measure
  those in the signal list.
- **Average** (CISPR average): the mean of the envelope; low for pulses, equal to peak for a
  steady carrier.
- **RMS**: root of the mean power.

## Corrections: antenna, cable, LISN

Every reading is corrected per frequency for what lies between the device under test and the
radio. **Level... > Corrections...** chooses one table of each kind; they are added up:

- **Antenna**: antenna factor in dB(1/m). With an antenna chosen the readings are field strength in
  **dBuV/m** and can be compared with the radiated limits.
- **Cable**: cable loss in dB, as a positive number. A table with only negative values (an S21
  export of a network analyser) is taken as loss: the sign is turned round on import.
- **LISN**: the correction factor (voltage division factor) of the line impedance stabilisation
  network, for conducted measurements.
- **Other**: anything else in the path, for example an attenuator or limiter (positive) or a
  preamplifier (its gain negative).
- **Own table**: points typed by hand (the old **Transducer**), added on top.

The tables are kept in the settings database, under a name per kind, so several antennas and
cables can be stored and chosen. **Import CSV...** reads one from a file (PC: the file dialog; Pi:
a USB stick), asks the kind and a name (the file name is proposed; the same name replaces the
table). **Delete table...** removes one.

The CSV file has one point per line: frequency in the first column, the correction in dB in the
second; further columns are ignored. Separators `,` `;` tab or spaces; with `;` a decimal comma is
allowed. Lines starting with `#` are comments. Text lines before the numbers are headers: `Hz`,
`kHz`, `MHz` or `GHz` in the first column sets the unit of the frequencies (for example
`Frequency (MHz),AF (dB/m)`); without one they are MHz (Hz when the numbers are above 100000).
Between the points the value is interpolated; outside them the first or last value is used.

```
Frequency (MHz),AF (dB/m)
30,18.5
100,12.0
300,14.1
1000,24.3
```

## Own table and own limit

The **own table** is typed as `MHz dB` points separated by `;`, with rising frequency, for example
`30 18.5; 100 12; 300 14; 1000 24`.

An **own limit** line is typed the same way (quasi-peak); a step is two points with the same
frequency, for example `30 40; 230 40; 230 47; 1000 47`.

## Tips

- Start with peak and average over the whole range, then use **Peaks to list + measure**.
- A strong broadcast or mobile signal nearby is not interference of the device under test:
  measure once with the device switched off.
- Use an attenuator in front of the radio when a signal overloads it (ADC OVERLOAD), and add its
  loss as an **Other** correction table.

- [Instruments](Measuring-instruments)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
