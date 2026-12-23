The antenna analyser shows how well an antenna matches the radio: **SWR**, return loss,
impedance (R + jX), the Smith chart, all bands at once and the length of a coax cable. It
measures the reflection (**S11**) the same way as the [network analyser](Network-analyser#connecting-for-s11-reflection):
the transmitter sends one tone per point and the receiver measures what comes back at the same
time. So the radio must be **full duplex**: ADALM-Pluto or LimeSDR. A HackRF (half duplex) and an
RTL-SDR (receive only) cannot measure.

- You need a **SWR / return-loss bridge** or a **directional coupler**: TX to its input, the
  antenna (or cable) to its DUT port, its coupled port to RX. See
  [connecting for S11](Network-analyser#connecting-for-s11-reflection).
- Transmitting must be enabled in the settings (MENU - Transmit). RF is only on while a
  measurement runs, at a low level; the TX timeout applies.
- The ADALM-Pluto covers 70 MHz - 6 GHz: the HF bands are greyed out ("out of range"). A LimeSDR
  reaches HF.
- With the demo source a made-up antenna (resonances on 40 m, 20 m, 2 m and 70 cm behind 12 m of
  coax) answers, without calibration.

## On the screen: Antenna analyser (SWR of the demo antenna, 2 m)

![On the screen: Antenna analyser (SWR of the demo antenna, 2 m)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_antenna.png)

| No. | What | What it does |
|---|---|---|
| **1** | Status line | Band, kind of measurement (scalar = SWR only, vector = also impedance) and whether it is calibrated. |
| **2** | SWR curve | SWR over the band; the triangle is the marker, the green bar the part with SWR below 2. Tap the curve to put the marker there. |
| **3** | Values | At the marker: SWR, return loss, and the width with SWR below 2. |
| **4** | Start / Stop | Starts or stops the measurement (transmits a weak tone: transmitting must be allowed). |
| **5** | SWR > | The view: SWR, One frequency, Smith, All bands, Cable. |
| **6** | Band | Choose an amateur band: sets start and stop. |
| **7** | Start / Stop frequency | Type the edges of the sweep. |
| **8** | Marker | Puts the marker back on the lowest SWR. |
| **9** | Cal. > | Calibration with open / short / load at the end of the cable. |
| **10** | Setup > | Points, transmit level and receiver gain. |

## Connecting

![TX - bridge IN; bridge DUT port - feed line - antenna; bridge CPL (coupled port) - RX. Calibrate at the antenna end of the feed line.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/ant_connect.png)

*TX - bridge IN; bridge DUT port - feed line - antenna; bridge CPL (coupled port) - RX. Calibrate at the antenna end of the feed line.*

- Pluto **TX** to the bridge's **IN**, the bridge's coupled port **CPL** to Pluto **RX**.
- The feed line of the antenna on the bridge's **DUT** port. Calibrate at its far end (the
  **calibration plane**), so the feed line is not measured as part of the antenna.

## Keys

The soft keys at the right change with the view:

- **Start / Stop**: measures continuously (in **All bands**: **Scan**, one pass).
- The second key shows the view (for example **SWR >**) and opens the list of views: SWR, One
  frequency, Smith, All bands, Cable. Choosing one stops a running measurement.
- SWR and Smith: **Band**, **Start** and **Stop** (type the sweep limits), and **Marker:
  minimum** (the marker follows the lowest SWR) or, after you placed it, **Marker to minimum**.
- One frequency: the frequency (tap to type it), **Step** (100 Hz, 1 kHz, 10 kHz or 100 kHz;
  tap for the next one) and **Band**.
- Cable: the cable type with its velocity factor (tap for the next one: RG-58 0.66, RG-213
  0.66, RG-8X 0.78, Aircell 7 0.83, Ecoflex 10 0.86, H-155 0.79, LMR-400 0.85, 450 Ω ladder line
  0.91) and the measuring frequency (tap to type it).
- **Band** opens a list of the amateur bands this radio reaches (160 m, 80 m, 60 m, 40 m, 30 m,
  20 m, 17 m, 15 m, 12 m, 10 m, 6 m, 4 m, 2 m, 70 cm, 23 cm) and sets start and stop around the
  band (with some room on both sides) and the frequency of One frequency and Cable to its middle.
- **Marker**: tap the graph (SWR, Smith) or turn the knob to put the marker on a point.
- **Cal. >**: calibration (below).
- **Setup >**: **Points** (51, 101 or 201; tap for the next one), **Level** (transmit level in
  dB within the range of the radio, remembered per kind of radio) and **RX gain** (0-70 dB).
- The info line above the graph: the sweep range, **vector** or **scalar (SWR only)** and the
  calibration state (**not calibrated**; **demo antenna** with the demo source); in All bands the
  band being measured or calibrated. Bands the radio does not reach are marked **out of range**.
- The view, frequencies, step, points, RX gain, cable type and the band calibration are
  remembered.

## Views

- **SWR**: SWR over the sweep (1 - 5, log scale), the band shaded, the 2:1 line. Below: the
  minimum or marker with SWR, impedance, return loss and the bandwidth with SWR below 2.
- **One frequency**: large values at one frequency: SWR, |Z|, R, X, return loss, phase, the
  series L or C and Q, and a hint: **Resonant here (X close to 0)**, **Inductive (X > 0)**: the
  antenna is too long, or **Capacitive (X &lt; 0)**: too short for this frequency. The knob tunes
  (**knob = tune**); **Step** sets the tuning step.
- **Smith**: the impedance on the Smith chart with the SWR 2 circle, values of the marker and a
  small SWR graph.
- **All bands**: measures every band this radio reaches one after the other and shows its lowest
  SWR, where it is and a small graph. Tap a band to open it in the SWR view.
- **Cable**: the length of a coax cable from the phase of the reflection (group delay), with the
  velocity factor of the chosen cable type, and its loss. Leave the far end open or shorted.

Spans up to 1.6 MHz are measured as **vector** (magnitude and phase: impedance, Smith, cable).
Wider spans are **scalar**: SWR and return loss only. A real distance-to-fault plot is not
possible with these radios (that needs a phase-coherent sweep over many MHz).

### On the screen: View Smith (vector measurement)

![On the screen: View Smith (vector measurement)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_ant_smith.png)

| No. | What | What it does |
|---|---|---|
| **1** | Smith chart | The impedance over the band; the circle is SWR 2, the red ring the marker. |
| **2** | Values | At the marker: SWR, impedance, return loss, reflection, and the matching part (here a series capacitor). |
| **3** | SWR | The SWR curve of the same sweep. |

### On the screen: View All bands

![On the screen: View All bands](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_ant_bands.png)

| No. | What | What it does |
|---|---|---|
| **1** | Bands | Every amateur band once: lowest SWR (green below 2) and where it is. Scan measures them one after the other. |

## Calibration

Without calibration the cables and the bridge are part of the measurement.

![Steps 1-3: OPEN, SHORT and LOAD 50 ohm on the end of the feed line, step 4: the antenna on it and Start.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/ant_cal.png)

*Steps 1-3: OPEN, SHORT and LOAD 50 ohm on the end of the feed line, step 4: the antenna on it and Start.*

- SWR, One frequency, Smith, Cable: **Cal.** - **Open**, **Short**, **Load** (50 ohm) on the end of
  the cable where the antenna goes; a scalar sweep uses only open and/or short. The calibration
  is saved (per radio and set-up) and comes back when you open the screen again. A vector
  calibration (span up to 1.6 MHz) then only needs **Open** measured again: short and load follow.
- All bands: **Calibrate bands (open)** measures every band once with the cable end open; the
  scan then compares with it. A tick on a band = calibrated; the references are saved too.
- **Clear calibration** removes it.

## Measuring a cable

![The cable under test on the bridge's DUT port, its far end open or shorted.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/ant_cable.png)

*The cable under test on the bridge's DUT port, its far end open or shorted.*

1. Calibrate **OPEN**, **SHORT** and **LOAD** directly on the bridge's **DUT** port (view **Cable**).
2. Connect the cable to be measured; leave its far end open (or shorted).
3. Choose the cable type (velocity factor) and **Start**: length, electrical length and loss.
   Choose a frequency where nothing is connected at the far end.

- [Network analyser (VNA)](Network-analyser)
- [Measuring instruments](Measuring-instruments)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
