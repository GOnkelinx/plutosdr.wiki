Receive and transmit converters (LNB, downconverter, upconverter) and the QO-100 satellite.
You always see and type the real frequency on the air; the SDR is tuned to that frequency
minus the converter LO. The crystal correction (tab Station) stays separate.

## On the screen: Tab Transverter

![On the screen: Tab Transverter](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_transverter.png)

| No. | What | What it does |
|---|---|---|
| **1** | Profile | Choose QO-100, an HF upconverter or your own transverter. The other settings then appear. |

## Profile

**Profile**: **Off (no converter)**, **QO-100**, **Transverter A** or **Transverter B**. Every
profile keeps its own settings and its own last frequency and mode: switching to QO-100 and
back returns to where you were. The first time QO-100 starts at 10489.750 MHz USB. **BAND**
on the main screen switches to QO-100 and back by itself (see [Band](Transceiver#band)).

## Converters

- **Receive converter (LNB, downconverter)**: **In use**; **LO frequency**: tap it to
  type the LO (negative = upconverter; for QO-100 see [LNB](Settings-Transverter#lnb-for-qo-100)); **Spectrum inverted (LO above the signal)**.
- **Transmit converter (upconverter)**: **In use** (off = the SDR transmits directly), **LO
  frequency**, **Spectrum inverted**.
- **Split (transmit linked to receive)**: **TX = RX + offset + XIT**; **Offset** (QO-100:
  -8089.5 MHz); **XIT (fine TX offset)**: -10 / +10 Hz, tap the value to type it, **0** resets
  it. XIT only moves the transmitter.

## LNB for QO-100

Some LNBs have two outputs with each its own LO: one for SSB / CW and one for DATV. The program takes the right
one by itself for each frequency, also with **BAND**, the band plan and the DATV screen.

- **Kind of LNB** fills in everything below:
  - **Standard LNB, Bullseye, Goobay (9750)**: one LO of 9750 MHz. SSB / CW arrives at 739.75 MHz. A normal LNB
    drifts tens of kHz, one with a TCXO such as the Bullseye much less. The beacon lock corrects both.
  - **PLL LNB with another reference (9739)**.
  - **Octagon Twin** (two outputs): SSB / CW at 432.775 MHz (70 cm, output 2) and DATV at 957 MHz (output 1).
  - **Converter to 10 m, 2 m, 70 cm or 23 cm**: for SSB / CW, such as the downconverter of DX-Patrol. An
    ADALM-Pluto does not receive 10 m.
  - **Own values**: shown when you typed other frequencies.
- **LO frequency for SSB / CW** and **LO frequency for DATV**: tap one to type the exact value of your LNB, for example
  10056.975 MHz. **Same** = one LO for both.
- **Output range of the LNB**: only for the warning below it, usually 400 to 2200 MHz.
- **At the input of the radio** shows the frequency that the radio really receives. Orange = the LNB or the radio
  cannot do that: check the LO.

The radio has one receive input: with an LNB with two outputs, connect the output you want to use, or both through a
switch or a satellite combiner. The LNB gets its power through the cable; always put a **bias-T with a DC block** in
front of the radio, that voltage destroys its input.

### On the screen: The LNB for QO-100

![On the screen: The LNB for QO-100](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_qo100.png)

| No. | What | What it does |
|---|---|---|
| **1** | Profile | QO-100. |
| **2** | Kind of LNB | Choose yours; the frequencies below are filled in. |
| **3** | LO for SSB / CW | Tap to type the exact value of your LNB. |
| **4** | LO for DATV | Only for an LNB with a second LO; else Same. Scroll down to see what arrives at the radio. |

## QO-100

The part **QO-100 beacon lock (LNB drift)**:

- **Beacon**: the lower CW beacon 10489.500, the middle PSK beacon 10489.750 or the upper CW
  beacon 10490.000 MHz.
- **Follow the beacon continuously**: the LNB drifts with temperature; the receiver keeps the
  beacon in its place. Small corrections move the demodulator, large ones retune.
- **LNB correction**: **Calibrate on beacon** measures the LNB error once (about 20 s; switches
  following off); **Reset** sets it back to 0. The line below shows the error, the lock state
  and the signal-to-noise ratio of the beacon. The measured error is remembered, together with
  the crystal correction it was measured with: when the crystal correction (tab
  [Station](Settings-Station#frequency-calibration)) changes later, the LNB correction follows, so
  the downlink stays in place. The beacon only corrects receiving; transmitting uses the
  crystal correction alone. The lock state on that line: **searching beacon**, **beacon locked**,
  **calibrated**, **beacon not found**, **beacon lock off** or **beacon outside the received band**
  (tune nearer to the beacon). **Calibrate on beacon** needs a running SDR (**Start an SDR first**).
- **Full duplex**, **Hear the own downlink while transmitting**: not possible with a half-duplex
  device such as the HackRF; the tab then says so.
- Uplink 2400.000-2400.500 MHz (narrowband) and 2401.5-2410.0 MHz (wideband). The radio transmits
  SSB/CW only on 2400.005-2400.490 MHz and DATV only with its centre on 2403.250-2409.750 MHz;
  elsewhere the transmitter refuses. These two ranges are rows of the list of transmit bands
  ("QO-100 SSB/CW" and "QO-100 DATV"); they apply only to the modes QO-100 SSB/CW and QO-100 DATV,
  and a row that is switched off stops transmitting in its mode. The note on this tab shows the
  ranges in use. The Pluto gives only a few mW at 2.4 GHz: a power amplifier
  is needed.

A dish with feed is an antenna: never transmit into it for tests. Transmitting must be
allowed (tab Transmit), the power is the one of the last time and the TX timeout applies.

## On the main screen

While a profile is in use, a small line on the main screen shows it: **QO-100  LNB ... Hz** with the
lock state (coloured), or the name of the transverter with its LO. With split it also shows **TX split
XIT ... Hz**. The band label says **QO-100 NB** (narrowband downlink), **QO-100 WB** (wideband) or
**QO-100**.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
