The network analyser measures how a device under test (**DUT**: filter, amplifier, cable,
antenna) passes a signal (**S21**, transmission) or reflects it (**S11**, reflection: return
loss, SWR, impedance, Smith chart). The transmitter sends one tone per point and the receiver
measures it at the same time, so the device must be **full duplex** with a TX and an RX port:
ADALM-Pluto and LimeSDR. A HackRF (one port, half duplex) and an RTL-SDR (receive only)
cannot be used as a VNA.

- Transmitting must be enabled in the settings (MENU - Transmit). The level is the one
  of the last time; RF is only on while a sweep runs; the TX timeout applies.
- **Vector** sweeps (span up to 1.6 MHz) measure magnitude and phase: phase, group delay,
  Smith chart and impedance. **Scalar** sweeps (any span, Pluto 70 MHz - 6 GHz) measure the
  magnitude only.

- [Connections overview](Connections)

## Connecting for S21 (transmission)

![TX - attenuator - DUT - RX. The arrows show the direction of the signal.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/vna_s21.png)

*TX - attenuator - DUT - RX. The arrows show the direction of the signal.*

- Pluto **TX** - attenuator 10-20 dB - DUT input; DUT output - Pluto **RX**.
- The attenuator protects the receiver and gives the DUT a clean 50 ohm source. Keep it in
  place during calibration and measurement.
- Amplifier as DUT: put extra attenuation after the amplifier and keep the level low. The
  Pluto RX must never get more than about 0 dBm.

## Calibrating S21

![Step 1 THRU: DUT replaced by a barrel. Step 2 (optional): both cable ends on 50 ohm loads.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/vna_s21_cal.png)

*Step 1 THRU: DUT replaced by a barrel. Step 2 (optional): both cable ends on 50 ohm loads.*

1. **Measurement** menu: choose **S21**, **Vector** or **Scalar**, and set start, stop, points,
   level and RX gain first. Changing them later makes the calibration invalid.
2. Remove the DUT and connect the two cable ends with a **thru** (barrel / SMA female-female).
   **Cal.** menu: press **Thru**. The sweep starts by itself (vector: continuously) and the next
   complete sweep is stored (as many sweeps as the averaging). The key gets a tick and the
   status line says the calibration is stored.
3. Optional, vector only: remove the thru, put a **50 ohm load** on both cable ends and press
   **Isolation**. This removes the leakage from TX to RX and helps for deep stop-bands.
4. Connect the DUT again. Vector: **do not stop the sweep** - the calibration is only valid in
   the session in which it was measured.

The calibration state is shown at the top right: yellow while a calibration sweep runs, green
when valid, red when invalid (vector session stopped, setting changed or TX timeout: calibrate
again). A scalar thru calibration stays valid after Stop as long as start, stop, points, level
and RX gain stay the same.

**Kept calibrations.** Every measured standard is saved in the database, per radio and per set-up
(start, stop, points, level, RX gain). Opening the screen again, or coming back to that set-up,
loads it. A scalar calibration is valid at once. A vector calibration comes back marked "from an
earlier session": measure **one** standard again (S11: Open, S21: Thru) and the others are brought
into the new session with it, then the calibration is valid. **Clear calibration** also removes the saved one.

## Connecting for S11 (reflection)

![TX - bridge IN; bridge DUT port - DUT; bridge CPL (coupled port) - RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/vna_s11.png)

*TX - bridge IN; bridge DUT port - DUT; bridge CPL (coupled port) - RX.*

- You need a **SWR / return-loss bridge** or a **directional coupler**: its input **IN** to the
  Pluto TX, the **DUT** (test) port to the DUT, the coupled port **CPL** (reflected signal) to
  the Pluto RX.
- The directivity of the bridge limits what you can measure: a bridge with 30 dB directivity
  can measure return loss up to about 25-30 dB (SWR down to about 1.1).

## Calibrating S11

![Calibration standards on the bridge's DUT port: OPEN, SHORT, LOAD 50 ohm.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/vna_s11_cal.png)

*Calibration standards on the bridge's DUT port: OPEN, SHORT, LOAD 50 ohm.*

1. **Measurement** menu: choose **S11**, vector or scalar, set the sweep and the level.
2. Put the standards on the DUT port of the bridge - or on the end of the cable that goes to
   the DUT, so that the cable is calibrated out (reference plane):
   **Open** (nothing, or an open cap), **Short**, **Load** (50 ohm). Press the key of each
   standard while it is connected and wait for the tick.
3. Connect the DUT. Vector: keep the sweep running.

- Vector with all three standards: full one-port correction (open/short/load): SWR, impedance
  and Smith chart are corrected for the bridge and the cable.
- Vector with only Open or only Short: a simple response correction (less accurate).
- Scalar: Open and/or Short (averaged) are the 0 dB reference for return loss and SWR; Load is
  not used.

## The screen

- Top line: S21/S11, vector/scalar, format, points measured / total, sweep time; while
  transmitting the TX time left; **OVERLOAD** in red when the receiver is near full scale
  (lower the level or the RX gain). At the right the calibration state. The **?** in the
  title bar opens this page.
- Graph: tap or drag to move the active marker; the tuning knob moves it point by point.
- Under the graph the marker values: S21 level in dB (vector: also phase and group delay);
  S11 return loss, SWR and (vector) impedance R + jX in ohm; with two markers also the
  difference M2-M1.
- The menu keys at the right: **Sweep**, **Measure**, **Format**, **Cal.**, **Marker**,
  and **Start / Stop**. Below them the six keys of the chosen menu.
- Before the first sweep the graph says **Press Start**; during the first sweep
  **measuring...**. A wider vector span than 1.6 MHz gives **Vector: span max 1.6 MHz (scalar for
  wider sweeps)** in the title bar.

### On the screen: Network analyser

![On the screen: Network analyser](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_vna.png)

| No. | What | What it does |
|---|---|---|
| **1** | Sweep | Start, stop, span and number of points. |
| **2** | Measure | S21 or S11, vector or scalar, level and gain. |
| **3** | Format | dB, phase, delay, SWR or Smith chart. |
| **4** | Cal. | Calibrate first, without the device under test. |
| **5** | Marker | Two markers, to the maximum or minimum. |
| **6** | Start / Stop | Starts measuring and switches the transmitter on. |
| **7** | Keys | The settings of the menu chosen above. |
| **8** | Graph | Tap or drag to move the marker. |
| **9** | Calibration | Green = calibrated, red = do it again. |

## Sweep menu

- **Start**: start frequency (default 140 MHz). When stop is not above start, stop becomes
  start + 1 MHz.
- **Stop**: stop frequency (default 150 MHz).
- **Center**: moves the sweep, the span stays.
- **Span**: width around the center. Vector: at most 1.6 MHz (a wider span is cut to 1.6 MHz
  around the center, with a message).
- **Points**: 11 to 401 (default 201).
- **Sweep: continuous / single**: continuous repeats the sweep (default); single stops after
  one sweep (switching while running stops after the current sweep).

Frequencies are limited to 1 MHz - 6 GHz and to the range of the device.

## Measurement menu

- **S21 (through) / S11 (reflection)**: what is measured (default S21); tap to switch. Each has
  its own calibration.
- Tap **Vector / Scalar**, **IF bandwidth** and **Averaging** to go to the next value; **Level
  (TX)** and **RX gain** open the keypad.
- **Vector (phase) / Scalar (amplitude)**: the sweep kind (default scalar).
- **Level (TX)**: transmit gain in dB within the range of the device. Remembered
  (first time: the minimum).
- **IF bandwidth**: 3000, 750 (default), 188, 47 or 12 Hz. Narrower = less noise, deeper
  measurements, slower sweep.
- **Averaging**: 1x (off, default), 2x, 4x, 8x, 16x sweeps averaged.
- **RX gain**: receiver gain in dB (default 30 dB). Lower it at OVERLOAD.

## Format menu

- **Log mag**: level in dB (always available).
- **Phase**: degrees (vector only).
- **Group delay**: ns (vector only).
- **SWR**: S11 only.
- **Smith**: Smith chart, vector S11 only.

Formats that are not available in the current measurement are grey; tapping one says why
(**Only in vector mode** / **Only with S11**). The format is remembered, like the sweep, the
measurement settings and the markers.

## Cal. menu

- S21: **Thru**, **Isolation**, **Clear calibration**, **Explanation**.
- S11: **Open**, **Short**, **Load**, **Clear calibration**, **Explanation**.
- A tick shows a stored standard. A standard key starts a sweep when none runs (vector: a
  continuous one). **Clear calibration** removes all standards of the current measurement.
  **Explanation** opens the calibration section of this page.

### On the screen: Cal. (S21)

![On the screen: Cal. (S21)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_vna_cal.png)

| No. | What | What it does |
|---|---|---|
| **1** | Cal. | The calibration keys. |
| **2** | Thru, Isolation | Measure with a cable instead of the device (Thru), then with the ends terminated (Isolation). Clear calibration starts over; Explanation shows the steps. |
| **3** | Calibration state | Red: no calibration yet. |

## Marker menu

- **Marker 1 / Marker 2**: selects the active marker and switches it on (marker 1 is on by
  default, marker 2 off).
- **Active marker off / on**.
- **To maximum / To minimum**: puts the active marker on the highest / lowest point (Smith
  chart: largest / smallest reflection).
- **Marker frequency**: type a frequency; the marker goes to the nearest point.

## Start / Stop

**Start** begins sweeping (single or continuous) and switches RF on; **Stop** ends it and
switches RF off. After Stop a vector calibration is no longer valid. For long sessions raise
the TX timeout in the settings.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
