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
back returns to where you were. The first time QO-100 starts at 10489.750 MHz USB. The BAND
key shows the QO-100 band plan while QO-100 is active.

## Converters

- **Receive converter (LNB, downconverter)**: **In use**; **LO frequency**: **9750** (standard
  LNB) or **9739** MHz (common for modified PLL LNBs or an external reference), or tap the frequency to type any LO
  (negative = upconverter); **Spectrum inverted (LO above the signal)**.
- **Transmit converter (upconverter)**: **In use** (off = the SDR transmits directly), **LO
  frequency**, **Spectrum inverted**.
- **Split (transmit linked to receive)**: **TX = RX + offset + XIT**; **Offset** (QO-100:
  -8089.5 MHz); **XIT (fine TX offset)**: -10 / +10 Hz, tap the value to type it, **0** resets
  it. XIT only moves the transmitter.

## QO-100

- **Beacon**: the lower CW beacon 10489.500, the middle PSK beacon 10489.750 or the upper CW
  beacon 10490.000 MHz.
- **Follow the beacon continuously**: the LNB drifts with temperature; the receiver keeps the
  beacon in its place. Small corrections move the demodulator, large ones retune.
- **LNB correction**: **Calibrate on beacon** measures the LNB error once (about 20 s; switches
  following off); **Reset** sets it back to 0. The line below shows the error, the lock state
  and the signal-to-noise ratio of the beacon. The measured error is remembered.
- **Hear the own downlink while transmitting** (full duplex): not possible with a half-duplex
  device such as the HackRF.
- Uplink 2400.000-2400.500 MHz (narrowband) and 2401.5-2409.5 MHz (wideband). The Pluto gives
  only a few mW at 2.4 GHz: a power amplifier is needed. Outside the uplink passbands the
  transmitter refuses.

A dish with feed is an antenna: never transmit into it for tests. Transmitting must be
allowed (tab Transmit), the power is the one of the last time and the TX timeout applies.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
