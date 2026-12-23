Part of the [digital modes overview](Digital-modes). List group **Tone signalling**.

## 5-tone selcall

Selective calling with a sequence of audio tones, used on FM by fire brigades, ambulances, taxi and
company radio networks and by some radio amateur repeaters: every digit is one tone of 33-100 ms, a
call is usually 5 digits. The decoder recognises the tone set from the tones themselves, there is
nothing to choose: **CCIR** (100 ms), **CCIR-2** (70 ms), **EEA** (40 ms), **EIA** (33 ms), **ZVEI 1/2/3**
and **PZVEI** (70 ms), **DZVEI** (100 ms). Own implementation, in every build. Receive only.

- **Mode**: **FM** (narrow) is set when the decoder is chosen. Put the red line on the channel. The
  decoder listens before the squelch.
- **One line per call**: time (UTC), tone set, the number, the measured tone length. The digit
  **E** repeats the digit before it (two equal digits cannot follow each other as tones): it is already
  replaced in the number; **A** is usually the group digit (a call to a group of radios).
- **ZVEI** without a number means ZVEI 1, 2, 3 or PZVEI: their digits 0-9 are the same tones; only a
  letter in the call tells them apart, and then the name of the set is shown.
- **Table**: every number heard, with its tone set, how often and when last.
- **Status line**: the number of calls and **tone** while a tone is being received.
- A long first tone (Ericsson: 700 ms, to wake up the radios) is allowed. A single long tone (a 1750 Hz
  tone burst) or speech gives no call.
- The tone sets follow the Selcall tables of Wikipedia; manufacturers do not always agree on the
  letters A-F.

## MDC1200

Motorola's short data burst on FM voice channels: the "brrp" at the start or end of a transmission that
says which radio keys up (PTT ID), and also emergency, call alert and other commands. 1200 bit/s
(tones 1200 and 1800 Hz), with error correction and a checksum. Own implementation after the published
format, in every build. Receive only.

- **Mode**: **FM** (narrow) is set when the decoder is chosen. Put the red line on the channel.
- **One line per packet**: time (UTC), **unit** (the radio's id, 4 hex digits as on Motorola radios),
  op and arg (the command, in hex) and its name when known: **PTT ID (start)** / **PTT ID (end)**,
  **Emergency**, **Call alert**. A two-part packet (call alert, messages) shows the 4 bytes of the second
  part after **+**.
- **Table**: every unit heard, its last message, how many packets and when last.
- **Status line**: the number of packets and **receiving** during a burst.

## ALE 2G (HF automatic link establishment)

ALE (MIL-STD-188-141, "2G ALE") is how HF stations call each other automatically: radios scan a list of
channels, and a station calls another one by its address. Used by the military, by aid organisations
and by radio amateurs (HFLink channels). The signal is 8 tones between 750 and 2500 Hz, 125 tones a
second, with error correction (Golay) and every word sent three times. Own implementation, in every build.
Receive only.

- **Mode**: **USB** is set when the decoder is chosen. Tune to the channel's dial frequency (PRESET has the
  amateur channels); the decoder accepts about 50 Hz of tuning error.
- **One line per frame**: time (UTC) and who calls whom: **W2XYZ calls K1ABC** (**answer expected** when the
  caller asks for a reply, TIS), **sounding W2XYZ** (a station that only announces itself, so others can
  measure the channel) or **call to K1ABC**. Under it: **AMD:** short text messages sent in the frame, **LQA**
  reports (bit error rate, SINAD and multipath that a station measured) and other commands in hex.
- **Table**: every station heard, its role in the last frame (**calling**, **called**, **sounding**), how
  many frames and when last.
- **Status line**: frames and words received, **receiving** while a frame comes in.
- Works down to about 3 dB below the noise in 3 kHz. 3G ALE (PSK) and the data modes after a link is up
  are not decoded.

## HF selcall (CCIR 493-4)

Selective calling of HF land-mobile networks (Codan, Barrett, the UN 6-digit standard): 100 Bd FSK on
1700 / 1870 Hz in USB (set when the decoder is chosen; no preset list, type the channel with
**Custom frequency...**). Tune the dial frequency of the channel in USB; the decoder accepts about +-30 Hz.
Each call shows the called and the calling address (4 or 6 digits) and the type: selcall, beacon request,
telcall (with the telephone number), pagecall (with its text), GPS position (decimal degrees), GPS or
status request, hang up, emergency. Damaged symbols are taken from the repeat that every call carries.
The table lists every caller with its last call.

## FleetSync

Kenwood FleetSync data bursts on FM channels (business radio): the PTT ID of a radio that keys up,
status numbers, emergency, short text messages. FleetSync I and II, 1200 and 2400 bit/s, are recognised
by themselves. Mode NFM is set; put the red line on the channel (no preset list). A radio is shown as fleet-unit (e.g. 107-1772); the table keeps every radio with its last
message. Command and sub-command bytes are shown raw because their full meaning is not published.

## UV-K5 messenger

Text messages of the Quansheng UV-K5 custom firmwares with a "messenger" (FFSK 1200 bit/s on FM, the
format of the kamilsss655 firmware and its forks). Tune the channel the radios use in NFM. Plain messages
are shown in full, encrypted messages and delivery receipts as such. The 700 / 450 bit/s FSK modes and
the older joaquimorg messenger are not decoded.

## R09 tram / bus telegrams

R09.1x telegrams (VDV 420) that trams and buses send at reporting points to request priority at traffic
lights. **PRESET** lists 170.81 (Dresden), 170.45 (Berlin), 153.87, 150.91 and 150.81 MHz; mode NFM is
set. Each telegram shows the line, the course (run
number), the destination / route, the reporting point with its kind (advance notice, check-in, check-out,
door closed), priority and delay. 2400 and 1200 bit/s are tried side by side. The table keeps every
line / course with its last reporting point. Reporting point numbers are defined by each operator.

## Settings

The tone signalling decoders have no settings: tone sets, bit rates and tuning errors are found in the
signal itself. All are receive only.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
