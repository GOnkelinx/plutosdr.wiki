Part of the [digital modes overview](Digital-modes). List group **Sensors**.

## ISM sensors

Wireless weather sensors, thermometers and remote controls on the licence-free ISM bands, decoded the
way rtl_433 does: choose **ISM sensors (rtl_433-like)** and pick a frequency with **PRESET**: 433.92 MHz,
868.3 MHz, 915 MHz, 315 MHz, 345 MHz (Honeywell 5800 / 2GIG alarm sensors, America) or 868.95 MHz (Visonic
PowerCode). Mode AM is set, but the decoder reads the IQ signal itself: filter and squelch do not matter. The decoder looks at 360 kHz around the red line at once, so sensors that are 50-100 kHz
off (cheap crystals) are still found.

Known devices:

| Kind | Devices | Check |
|------|---------|-------|
| 433 MHz OOK | Nexus-TH and compatibles (FreeTec NC-7345, TFA 30.3209, Solight TE82S) | three equal repeats |
| 433 MHz OOK | LaCrosse TX141TH-Bv2 (also TFA, ORIA) | LFSR digest |
| 433 MHz OOK | Fine Offset WH2 / WH5 (Telldus, Renkforce) | CRC-8 |
| 433 MHz OOK | Oregon Scientific v2.1: THGR122N, THGR228N, THN132N | nibble sum |
| 433 MHz OOK | Remotes and doorbells with an EV1527 or PT2262 chip | two equal repeats |
| 868 MHz FSK | LaCrosse TX29-IT, TX35-IT (IT+, also TFA Dostmann) | CRC-8 |
| 868 MHz FSK | Bresser 5-in-1 weather station, Bresser Pro rain gauge | inverted copy |
| 868 MHz FSK | Bresser 6-in-1 / 7-in-1 family: weather station, thermo/hygro, pool, soil probe (also Ventus, Froggit) | LFSR-16 digest + sum |
| 433 MHz FSK TPMS | Tyre pressure: Citroen / Peugeot (VDO, also Fiat, Mitsubishi) | XOR |
| 433 MHz FSK TPMS | Tyre pressure: Renault (Clio, Captur, Zoe, maybe Dacia) | CRC-8 |
| 433/315 MHz FSK TPMS | Tyre pressure: Ford (Fiesta, Focus, Kuga, Transit ...) | sum |
| 433 MHz FSK TPMS | Tyre pressure: Hyundai / Kia (VDO) | CRC-8 |
| 433 MHz FSK TPMS | Tyre pressure: Toyota (Pacific PMV-C210) | CRC-8 + pressure sent twice |
| 315 MHz FSK TPMS | Tyre pressure: Pacific PMV-107J (Toyota, North America) | CRC-8 + pressure sent twice |

- **Output**: a line per new reading: time (UTC), device, its id and channel, the values (temperature,
  humidity, wind, gusts and direction, rain total, UV, soil moisture, the code of a remote), "battery
  LOW" when the sensor says so, the frequency and the signal level. The repeats of one transmission and
  the same reading again within 30 s give no new line.
- **Table**: every device heard with its last values, battery state, signal level (dB above the noise)
  and frequency offset from the red line.
- **Status line**: bursts received and how many readings came out of them. Many bursts and no readings
  means signals of devices that are not (yet) known.
- **Remotes**: the code is shown as 6 hexadecimal digits (EV1527: 20-bit address + 4 key bits); when it
  also reads as a PT2262 code the twelve tristate positions (0, 1, F) are given as well.
- The id of most sensors changes when the batteries are replaced.
- **Tyre pressure (TPMS)**: the sensors in the wheels of a car send the tyre pressure (shown in kPa and
  bar, above the outside air) and the temperature, mostly only while driving or just after a stop; a car
  passing by is heard for a moment. The id is the sensor's own number (fixed for its life).

**Alarm sensors, doorbells and key fobs.** Besides weather sensors and tyre sensors the ISM decoder also
recognises common fixed-code security devices: Kerui-type PIR, door and water sensors (EV1527), Chuango,
X10 Security, Honeywell 5800 / 2GIG (345 MHz), Honeywell ActivLink doorbells and sensors (433 and 868 MHz),
the Elro DB286A doorbell and Visonic PowerCode (868.95 MHz). The line shows the kind of device, its id or code
and the state it reports (open, closed, motion, tamper, ring, battery low ...). Rolling-code remotes (car keys,
garage doors) are not decoded.

## Limits

- Only the devices in the table; rtl_433 knows more than 200 others. Unknown signals are counted but
  not shown.
- Receive only: the decoder never transmits.
- A sensor needs about 5 dB over the noise in 512 kHz; a short antenna for the band helps a lot.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
