Part of the [digital modes overview](Digital-modes). List group **Networks**.

These decoders only show what a network says **about itself**: which base stations there are, their
identity, channels and capabilities. They never decode calls, messages or the identities of telephones;
listening to other people's communication is not allowed (in Belgium: law on electronic communications).

## DECT

DECT is the standard of cordless home and office telephones (and baby monitors, intercoms): 1880-1900 MHz
in Europe, 10 carriers 1.728 MHz apart, 24 time slots of 417 us in every 10 ms frame (12 from the base
station, 12 from the handsets). Every base station keeps at least one "dummy bearer" on the air, also when
nobody calls, with its identity and system information. Own implementation, in every build. Receive only.

- **Radio**: the device must reach 1.9 GHz (ADALM-Pluto, HackRF, LimeSDR; an RTL-SDR does not). A short
  antenna is enough indoors.
- **Tuning**: choose **DECT**, then a carrier from the frequency list (carrier 0 = 1897.344 MHz down to
  carrier 9 = 1881.792 MHz) and put the red line on it. The decoder reads the IQ signal itself (2.048 MHz
  around the red line, one carrier): mode, filter and squelch do not matter. Base stations change carrier
  now and then; try the others when nothing comes in.
- **Text**: a line for every new base station: its identity (**RFPI**, shown as access rights class,
  manufacturer code EMC and fixed part number FPN, or the codes of classes B-E) and, once the system
  information has come in (every 160 ms, all parts within about 3 s), the slot and carrier of the dummy
  bearer, the number of transceivers, the carrier it scans next and its capabilities (GAP, G.726 speech,
  authentication, encryption, registration open, handover), level and frequency error. A new line only
  when something changes.
- **Table**: per base station the slots it sends in on this carrier (counted from the slot its system
  information names; a call shows as a second slot, its handset 12 slots later), level, frequency error,
  information and when it was last heard. Before the system information is known the slots are only counted
  ("2x").
- **Status line**: carrier, bursts found and with a good checksum, number of base stations.
- Needs about 12 dB signal-to-noise in the DECT channel (a base station in the house: far more).
  Frequency errors up to +-50 kHz are fine.

## TETRA

TETRA is the digital radio system of police, fire brigade, ambulances, public transport and other
professional users (in Belgium: ASTRID). Base stations send continuously on their main carrier; besides
speech and messages (encrypted, and never decoded here) every cell broadcasts who it is. In Europe the
emergency services use 380-400 MHz (downlink 390-395 MHz), other users 410-430 MHz and 450-470 MHz.
Own implementation, in every build. Receive only.

- **Tuning**: choose **TETRA** and put the red line on the middle of a TETRA carrier (a 25 kHz wide signal
  that is always on; carriers are on a 25 kHz grid, sometimes shifted by 6.25 or 12.5 kHz). The decoder reads
  the IQ signal itself (72 kHz around the red line): mode, filter and squelch do not matter. Frequency errors
  up to about +-2 kHz are fine.
- **Text**: a line for every new cell and when its information changes: network (**MCC** = country,
  **MNC** = network, **CC** = colour code of the cell), **location area**, downlink and uplink frequency of
  the main carrier, cell load, the services it offers (registration, voice, circuit data, packet data,
  air interface encryption, ...), security class and whether terminals must authenticate, level and
  frequency error.
- **Table**: per cell network, location area, downlink / uplink, level, frequency error, information and
  when it was last heard.
- **Status line**: good bursts, blocks with a bad checksum, number of cells.
- Needs about 10 dB signal-to-noise in the 25 kHz channel. Only the main carrier of a cell carries this
  information; other carriers of the same base station (traffic only) show nothing.

## TETRAPOL

**TETRAPOL (signalling)**: tune to a TETRAPOL base station (12.5 kHz, 8 kbit/s GMSK, mostly 380-400 MHz or VHF) in NFM.
The decoder finds the frame sync and the scrambling constant (SCR), and says whether it hears a control channel (data frames) or a traffic channel (voice frames).
On a control channel it reads the cell (country, network, location area, BN, RSW, BS, uplink scrambling) and every signalling message: neighbour cells with their channel numbers, group lists and compositions, group and open-channel activations (talkgroup OG, channel, scrambling, clear or encrypted, who started it), emergencies, paging, private calls, rejections with their cause, and data messages and short data (shown as text when it is readable).
On a traffic channel it shows the call's group and the identity (TTI) of the terminal that is talking.
The table lists the cell, its neighbours, active group calls with their channel and when they were last heard, open channels and emergencies.
Channels are shown as numbers: their frequency depends on the network. Speech is not decoded, and encrypted contents stay unread.
VHF coding needs about 18 dB signal-to-noise; UHF works from about 15 dB.

## GSM

GSM (2G) is the oldest mobile telephone network still on the air in many countries (in Europe 900 MHz:
downlink 925-960 MHz, and 1800 MHz: downlink 1805-1880 MHz). Every cell has one carrier that never stops
(the BCCH carrier); on it the cell says who it is and which carriers its neighbours use. Own
implementation, in every build. Receive only.

- **Radio**: 900 MHz works with every device; 1800 MHz needs an ADALM-Pluto, HackRF or LimeSDR.
- **Tuning**: choose **GSM** and put the red line on the middle of a GSM carrier (200 kHz raster; in the
  waterfall a 200 kHz wide signal that is always on). The decoder reads the IQ signal itself (1 MHz around
  the red line): mode, filter and squelch do not matter. Frequency errors up to +-20 kHz are fine; the
  decoder measures the error itself (a GSM base station is accurate to 0.05 ppm, so the offset shown is
  in practice the error of your own radio's crystal).
- **Text**: a line for every new cell and when its information changes: carrier (and its ARFCN number),
  **BSIC** (network colour code - base station colour code), network (**MCC** = country, **MNC** = operator),
  **LAC** (location area) and **CI** (cell identity), the minimum level for access, how often phones update
  their location, GPRS, whether 3G/4G neighbours are announced, the neighbour carriers (ARFCN) and the
  other carriers of the cell, level and frequency error.
- **Table**: per cell carrier, network, LAC, cell identity, BSIC, level, frequency error (in Hz and ppm),
  information and when it was last heard.
- **Status line**: frequency correction bursts (FCCH), synchronisation bursts (SCH), system information
  blocks (good and damaged), number of cells.
- Needs about 7 dB signal-to-noise in the 200 kHz channel. Only BCCH carriers carry this information;
  traffic carriers of the same cell show nothing. Many operators have switched GSM off: then nothing comes in.

## LTE

LTE (4G) cells broadcast, in the middle 1.08 MHz of every channel, who they are and how the channel is
built: the physical cell ID (0-503) in two synchronisation signals and the "master information block" in
the broadcast channel. The decoder reads only that. Own implementation, in every build. Receive only.

- **Radio**: 800 and 900 MHz work with every device; 1800 and 2600 MHz need an ADALM-Pluto, HackRF or
  LimeSDR.
- **Tuning**: choose **LTE cell information** and put the red line on the centre of an LTE downlink channel
  (100 kHz raster; in the waterfall a flat block 5, 10, 15 or 20 MHz wide; the centre is the middle of the
  block). PRESET has common European channel centres. Frequency errors up to +-30 kHz are found by the
  decoder; the offset shown is in practice the error of your own radio's crystal.
- **How it works**: once a second 50 ms of signal are searched (this keeps the load low): the cell ID,
  FDD or TDD, the cyclic prefix and the frequency offset, then the broadcast channel.
- **Text**: a line for every new cell and when its configuration changes: cell ID, FDD/TDD, channel
  bandwidth, number of transmit antennas (1, 2 or 4), system frame number, frequency offset and SNR.
- **Table**: per cell its ID, duplex mode (**ext** = extended cyclic prefix), bandwidth (MHz and resource
  blocks), antennas, **PHICH** configuration (resource 1/6 ... 2, **ext** = extended duration), frame number,
  level of the reference signals, SNR, frequency offset and when it was last heard.
- **LTE-M**: the column LTE-M shows whether the cell also serves LTE-M (eMTC) devices: "no", or the SIB1-BR
  scheduling value from the MIB.
- **Status line**: the cell found last, how many of the searched blocks gave the broadcast channel, number
  of cells, frequency offset; while nothing is found the strength of the best synchronisation signal (PSS,
  0-1; a cell gives more than 0.12).
- Works from about 3 dB signal-to-noise. Only the strongest cell on the frequency is shown at a time;
  neighbours with the same channel appear when they are stronger.

## NB-IoT

Put the red line on the middle of an NB-IoT anchor carrier (180 kHz wide; in an LTE channel, in its guard band or on
its own). Every 3 s the decoder searches 100 ms: the narrowband sync signals (NPSS, NSSS) give the cell ID
(NCellID 0-503) and the frame timing, the narrowband broadcast channel gives the MIB-NB.
The table shows per cell: operation mode (in-band with the same or another LTE cell ID, guard band, standalone; with
the raster offset), antennas, frame number, the SIB1-NB scheduling (repetitions, block size), level, SNR, offset.
The search covers +-30 kHz. Only broadcast information is decoded, no traffic.

## Sigfox

Sigfox devices (meters, trackers, alarm sensors) send short messages at 100 bit/s in a very narrow signal
(about 100 Hz) somewhere in 868.034-868.226 MHz, each message three times on different frequencies.
Tune to 868.130 MHz. Every message gives one line: device id, sequence number, payload in hex and the
frequency it was sent on; the table keeps one row per device with how many of the three transmissions were
heard. The payload is shown as sent (its meaning depends on the device); the authentication code cannot be
checked. Needs about 10 dB signal-to-noise in 100 Hz; a good antenna for 868 MHz helps.

## Bluetooth LE advertisements

Bluetooth Low Energy devices (phones, watches, tags, sensors) announce themselves on three advertising
channels: 2402, 2426 and 2480 MHz. Tune to one of them (any one: devices use all three). Each new device gives
a line with the packet type, its address (public or random; random addresses of phones change every few
minutes), name, manufacturer data, service UUIDs and TX power; the table lists every device heard. Only
LE 1M advertisements on the advertising channels are read: extended advertising shows its header only, and
connections are not followed. Needs a radio that reaches 2.4 GHz (ADALM-Pluto, LimeSDR, HackRF; not RTL-SDR).

## Limits

- Only one carrier at a time: calls on other carriers are not seen (DECT changes carrier per call).
- Not shown on purpose: paging (it carries handset identities), the C and M channels (call set-up) and the
  B-field (speech, data).
- US DECT 6.0 (1920-1930 MHz) has other carrier numbers: not in the list.
- TETRA: not shown on purpose: everything addressed to terminals (MAC-RESOURCE with subscriber
  identities, short data, call set-up), traffic and speech; nothing is decrypted. Direct mode (DMO,
  terminal to terminal) is not received.
- GSM: not decoded on purpose: paging (it carries the identities of telephones: IMSI / TMSI), access
  grants, dedicated and traffic channels, other timeslots and carriers. Only System Information types 1, 2,
  2bis, 2ter, 3 and 4 are read; everything else is dropped right after its type. Frequency hopping
  carriers and 3G/4G/5G are not received.
- Tested with generated signals only so far.
- LTE: not decoded on purpose: system information (SIB), paging and everything addressed to telephones;
  only the cell ID and the master information block are read.
- NB-IoT: only the cell ID and the MIB-NB, no system information or traffic. Sigfox: only RC1 (Europe,
  100 bit/s) uplinks; the authentication code is not checked, downlinks are not decoded. Bluetooth LE: only
  LE 1M advertisements, connections are not followed.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
