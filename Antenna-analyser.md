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

## Connecting

![TX - bridge IN; bridge DUT port - feed line - antenna; bridge CPL (coupled port) - RX. Calibrate at the antenna end of the feed line.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/ant_connect.png)

*TX - bridge IN; bridge DUT port - feed line - antenna; bridge CPL (coupled port) - RX. Calibrate at the antenna end of the feed line.*

- Pluto **TX** to the bridge's **IN**, the bridge's coupled port **CPL** to Pluto **RX**.
- The feed line of the antenna on the bridge's **DUT** port. Calibrate at its far end (the
  **calibration plane**), so the feed line is not measured as part of the antenna.

## Keys

- **Start / Stop**: measures continuously (in **All bands**: **Scan**, one pass).
- **View**: SWR, One frequency, Smith, All bands, Cable.
- **Band**: puts start and stop around a band (only the bands this radio reaches).
- **Start / Stop frequency**: type the sweep limits.
- **Marker**: tap the graph (SWR, Smith) or turn the knob to put the marker on a point; **Marker
  to minimum** follows the lowest SWR again.
- **Cal.**: calibration (below). **Setup**: number of points (51/101/201), transmit level,
  receiver gain.

## Views

- **SWR**: SWR over the sweep (1 - 5, log scale), the band shaded, the 2:1 line. Below: the
  minimum or marker with SWR, impedance, return loss and the bandwidth with SWR below 2.
- **One frequency**: large values at one frequency: SWR, |Z|, R, X, return loss, phase, the
  series L or C and Q, and a hint (antenna too long or too short). The knob tunes; **Step**
  sets the tuning step.
- **Smith**: the impedance on the Smith chart with the SWR 2 circle, values of the marker and a
  small SWR graph.
- **All bands**: measures every band this radio reaches one after the other and shows its lowest
  SWR, where it is and a small graph. Tap a band to open it in the SWR view.
- **Cable**: the length of a coax cable from the phase of the reflection (group delay), with the
  velocity factor of the chosen cable type, and its loss. Leave the far end open or shorted.

Spans up to 1.6 MHz are measured as **vector** (magnitude and phase: impedance, Smith, cable).
Wider spans are **scalar**: SWR and return loss only. A real distance-to-fault plot is not
possible with these radios (that needs a phase-coherent sweep over many MHz).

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
