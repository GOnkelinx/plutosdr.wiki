How the station is connected for QO-100 wideband DATV, and how to test it first without the
satellite. Frequencies are sky frequencies; the transverter / LNB profile QO-100 (Settings >
Transverter) does the conversion.

## Receive chain

Dish (60 cm or more) -> LNB with a stable oscillator (PLL LNB, preferably locked to 25 or
27 MHz from a GPSDO or a TCXO; a plain LNB drifts too much for narrow DATV) -> coax -> **bias
tee** (12-18 V for the LNB; 13 V = vertical, 18 V = horizontal: QO-100 is linear, choose the
polarisation that gives the strongest beacon) -> DC block -> SDR input. With LO 9750 MHz the
downlink 10491-10499.5 MHz arrives at about 741-750 MHz. Point the dish and turn the LNB with
the [dish finder](QO-100-dish-finder) (QO-100 DATV, receive view, **Dish finder...**): it gives
azimuth, elevation and LNB skew for your position and a beacon meter with a tone. Check the setup
on the beacon: in the [channel picker](DATV-channels) the beacon must be clearly visible;
with a beacon lock (transceiver, QO-100 SSB/CW) the LNB error is corrected.

## Transmit chain

SDR TX output (2.4 GHz, a few mW) -> **driver** -> **power amplifier** (typically 10-100 W,
depending on the dish and the symbol rate) -> short, low-loss coax -> **feed** for 2.4 GHz
(patch, helix or POTY dual-band feed in front of the dish, right-hand circular). Switch the
amplifier with its own sequencer or RF-sense and make sure it is off when you do not transmit.
Measure the power with a power meter and a directional coupler or an attenuator; never
transmit into an amplifier without a load.

Keep the signal at least 1 dB below the beacon (BATC band plan) and use the lowest symbol
rate that does the job. DATV has its own transmit timeout (Settings > Transmit > **Transmit
timeout DATV**, **Never** by default): set one when the amplifier must not stay on unattended.

## First on the bench

1. Without antenna: SDR TX -> attenuator (30 dB or more) -> spectrum analyser or a second
   receiver. Check the shoulders of the signal (no clipping: lower the power when they rise)
   and the frequency.
2. With the demo source of the program (no radio) the transmitter is looped back into the
   receiver: the picture must arrive in **Back from QO-100**.
3. Then on air with low power, **Receive own signal** on: raise the power slowly until the MER
   of your own signal is a few dB above what the mode needs, and no more.

- [Back to DATV](DATV)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
