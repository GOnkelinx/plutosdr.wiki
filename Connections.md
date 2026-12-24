How to connect the SDR, attenuators and the device under test for every instrument. Gold
circles are SMA sockets (coax), green circles audio jacks (sound card); the arrows show the
direction of the signal.

## Devices and their ports

![The SDRs and their antenna ports.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/devices.png)

*The SDRs and their antenna ports.*

- **ADALM-Pluto**: two SMA ports, **TX** and **RX**, full duplex: every instrument works.
- **LimeSDR**: TX and RX ports like the Pluto (use the TX/RX port pair the app selects). The LimeSDR USB covers
  100 kHz - 3.8 GHz, the **LimeSDR Mini** (v1.x and 2.0) 10 MHz - 3.5 GHz; the instruments keep to that range.
  Both drivers come with the program: LimeSuite (LimeSDR USB, Mini, Mini 2.0) and, as a spare, LimeSuiteNG
  (driver `limesuiteng`). A LimeSDR that both find is listed once, through LimeSuite.
- **HackRF**: one antenna port and half duplex (it cannot transmit and receive at the same
  time): no network analyser, no antenna analyser and no duplex test.
- **RTL-SDR**: receive only (24 MHz - 1.766 GHz): spectrum analyser, power meter, signal
  analyser, EMI receiver and the radio tester's TX test.
- The Wi-Fi scanner needs no SDR at all (it uses the computer's Wi-Fi adapter); its optional SDR
  sweep needs a radio up to 2.5 GHz (5/6 GHz: up to 6 GHz).

**Safety first:** the Pluto RX must never get more than about **0 dBm** (1 mW). Never connect
a transmitter directly: always through a power attenuator or a dummy load with a tap. All
instruments that transmit open with RF off and the level of the last time (check it before you
connect something), need transmitting enabled in the settings and stop at the TX timeout.

## Spectrum analyser, power meter, signal analyser

![Low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/rx_input.png)

*Low-level source through an attenuator, or a transmitter through a power attenuator, into the RX.*

Only the **RX** port is used. Start with plenty of attenuation and reduce it while watching
for the overload warning. Enter the attenuation in the instrument (level offset / attenuator)
so the readings are right.

The EMI receiver is connected the same way: a measuring antenna or a LISN (line impedance
stabilisation network) into the RX, with an attenuator or limiter in front when strong signals
are present (enter it as a correction table).

- [Spectrum analyser](Spectrum-analyser)
- [Power meter](Power-meter)
- [Signal analyser](Signal-analyser)
- [EMI receiver](EMI-receiver)

## Signal generator

![TX through an attenuator to the receiver under test.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/gen_output.png)

*TX through an attenuator to the receiver under test.*

Only the **TX** port is used. An attenuator after the TX gives low, well-defined levels and
protects the device under test.

- [Signal generator](Signal-generator)

## Function generator (audio)

The function generator does not use the SDR: CH1 is the left and CH2 the right channel of the
sound card output, the counter reads the sound card input chosen as microphone. Start at a low
level and never put a headset on your ears while you switch an output on.

- [Function generator (audio)](Function-generator)

## Network analyser (VNA)

![S21: TX - attenuator - DUT - RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/vna_s21.png)

*S21: TX - attenuator - DUT - RX.*

![S11: TX - bridge IN, bridge DUT port - DUT, bridge CPL - RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/vna_s11.png)

*S11: TX - bridge IN, bridge DUT port - DUT, bridge CPL - RX.*

- [Network analyser: connections and calibration](Network-analyser)

## Antenna analyser

![TX - bridge IN; bridge DUT port - feed line - antenna; bridge CPL - RX.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/ant_connect.png)

*TX - bridge IN; bridge DUT port - feed line - antenna; bridge CPL - RX.*

Like the S11 measurement of the VNA: an SWR bridge or directional coupler between TX, RX and the
feed line of the antenna. Calibrate at the antenna end of the feed line.

- [Antenna analyser](Antenna-analyser)

## Radio tester

![TX test: the radio under test transmits into a power attenuator; the Pluto receives.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_tx.png)

*TX test: the radio under test transmits into a power attenuator; the Pluto receives.*

![RX test: the Pluto transmits into the radio's antenna input; the radio's audio goes to the sound card.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_rx.png)

*RX test: the Pluto transmits into the radio's antenna input; the radio's audio goes to the sound card.*

![Duplex: both directions at once through a resistive splitter.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_duplex.png)

*Duplex: both directions at once through a resistive splitter.*

![AF: sound card output - device - sound card input.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/tester_af.png)

*AF: sound card output - device - sound card input.*

- [Radio tester](Radio-tester)

## QO-100 station

![Dish with LNB and 2.4 GHz feed; bias-tee to the RX; TX through a power amplifier to the feed.](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/qo100.png)

*Dish with LNB and 2.4 GHz feed; bias-tee to the RX; TX through a power amplifier to the feed.*

- Receive: the LNB converts 10489 MHz down to 739 MHz (LO 9750 MHz). It needs 12-18 V DC on
  the coax: a **bias-tee** puts DC towards the LNB and blocks it towards the Pluto. The app has
  no bias-tee switch; power the LNB externally.
- Transmit: 2400 MHz from the Pluto TX (a few mW) through a 2.4 GHz power amplifier to the
  feed. The dish is an antenna: never key the transmitter for tests, use a dummy load.
- Settings: MENU - Transverter, profile QO-100 (LNB LO 9750 MHz, beacon lock).

- [DATV (QO-100 wideband)](DATV)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
