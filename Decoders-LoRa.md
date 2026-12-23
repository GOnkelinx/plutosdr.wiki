Part of the [digital modes overview](Digital-modes). List group **LoRa**. MeshCore is in the
same group and has its own page:

- [MeshCore (LoRa)](MeshCore)

## On the screen: Meshtastic

![On the screen: Meshtastic](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_meshtastic.png)

| No. | What | What it does |
|---|---|---|
| **1** | Nodes | The stations heard, with the signal quality. |
| **2** | Settings | Lip of the page with keys and channels. |
| **3** | TX POWER | Transmit power for messages. |
| **4** | Status | Frequency, node id and how much transmit time is left this hour. |
| **5** | Messages | The received text. |
| **6** | TRANSMIT message | Write and send a message. |

## Common to all

LoRa is a chirp spread-spectrum modulation (Semtech) used in the 868 MHz (Europe), 433 MHz
and 915 MHz (America) ISM bands. A LoRa signal is defined by its spreading factor (SF 7-12),
bandwidth (62.5-500 kHz), coding rate and sync word; the receiver must use the same SF,
bandwidth and sync word as the sender (the coding rate is in each frame's header).

- **Mode**: **FM** is set, but the LoRa decoders do not use the audio: they cut the radio
  signal (IQ) around the red line directly from the SDR stream, as wide as the LoRa
  bandwidth. The audio spectrum is hidden and the speaker / headset stays silent.
- **No PTT**: controller and headset PTT are refused with a LoRa decoder; a tap on the **TRANSMIT** /
  **PTT** soft key opens the send window instead (Meshtastic, LoRa (adjustable) and MeshCore; LoRa-APRS sends nothing:
  "No PTT with a LoRa decoder").
- **Tuning**: on the channel centre frequency (**PRESET** lists the default channel of
  each region). The tuning knob, the mouse wheel, the frequency digits and taps in the
  spectrum / waterfall tune as in every other mode; tune back to the channel centre to decode
  (the decoder listens around the red line). The decoder measures and removes the frequency
  offset of every packet and reports it.
- **Every packet**: one or more lines, ending with "[SNR x dB, +y kHz]" (signal-to-noise
  ratio and frequency error).
- **Status line**: the number of packets and nodes, CRC errors, and the SNR of the last
  packet.
- Own implementation of the LoRa receiver (bit level checked against gr-lora_sdr), in every
  build. Sending: see [Sending Meshtastic messages](Decoders-LoRa#sending-meshtastic-messages) and
  [Sending raw LoRa frames](Decoders-LoRa#sending-raw-lora-frames).

## Meshtastic

Meshtastic: an off-grid text messaging mesh on LoRa. Three list entries, one per modem
preset (all 250 kHz bandwidth, sync word 0x2B):

- **Meshtastic LongFast** (SF11): the default preset of the Meshtastic apps.
- **Meshtastic MediumFast** (SF9).
- **Meshtastic ShortFast** (SF7).

Details:

- **Frequencies**: the default channel slot of the preset per region: LongFast 869.525 MHz
  (EU_868), 433.875 MHz (EU_433), 906.875 MHz (US); MediumFast 869.525, 433.125 and 913.125
  MHz; ShortFast 869.525, 433.875 and 918.875 MHz.
- **Decryption**: the default channel of the preset (default key "AQ==") is always tried;
  add other channels with their key in the settings (below). A packet of an unknown channel
  is shown as "encrypted, channel hash 0x.."; a direct message between two nodes as "private
  message (PKI encrypted)": those cannot be read.
- **Output**: time, [channel], sender (name when known, and node ID) > receiver: the text
  message, or a position (latitude/longitude, height), nodeinfo (long and short name),
  telemetry (for example the battery level) or the name of another packet type; then the hops used
  ("hops 1/3").
- **Node table** above the text: Node (ID), Name, Heard (last time), SNR and Position / info
  (position, short name, battery) of every node heard.

## LoRa (adjustable)

Raw LoRa frames with your own radio parameters, for example for LoRaWAN devices, sensors or
your own experiments. Nothing is decrypted or interpreted.

- **Frequencies**: 868.1, 868.3, 868.5 MHz (the LoRaWAN default channels in Europe) and
  433.175 MHz.
- **Output**: time, "LoRa N bytes CR 4/x" (and "(no CRC)" when the frame has none), then
  the bytes in hex and as text (non-printable characters as dots). A frame with a CRC error
  is shown as "CRC error" without its content.
- No node table.

## LoRa-APRS

APRS over LoRa, as sent by the common LoRa-APRS trackers and iGates (sync word 0x12, 125 kHz,
the frame is the APRS text "SOURCE>DEST,PATH:information"). Two list entries:

- **LoRa-APRS**: SF12, CR 4/5 (about 300 bit/s), the usual one: 433.775 MHz in Europe,
  439.9125 MHz in the UK.
- **LoRa-APRS 1200**: SF9, CR 4/7 (about 1200 bit/s): 434.855 MHz (Poland).

Each frame is one line: time, SOURCE>DEST,PATH, then the APRS information explained as for
packet radio (position with symbol and comment, Mic-E, object, message, status, weather,
telemetry), then SNR and frequency offset. The table above the text lists the stations heard:
callsign, path, time, SNR and the last position or information. Receive only.

## Sending Meshtastic messages

With a Meshtastic decoder running, the decoder view shows a line: frequency, preset, your node id
and the duty cycle left this hour. The transmit power is the **TX POWER** tile, the settings are in
the side tab **Settings** (**Settings...**). A tap on the **TRANSMIT** / **PTT** soft key opens the send window:

- **Channel** (the list next to the title): the primary channel of the running preset
  (LongFast, MediumFast or ShortFast, default key AQ==) and your own channels from the settings
  (**Meshtastic channels**). The last one used is remembered.
- **Text**: on-screen or real keyboard; **Enter** sends, like **Send**; **Cancel** closes. The
  counter shows the bytes against the 200-byte limit of the Meshtastic apps (accented letters
  and emoji take 2 to 4 bytes); longer text is cut off.
- **Announce name**: sends your node info (NODEINFO) on the channel instead of the text: long
  name = your **callsign** (Settings - Station), short name = its first 4 characters. Other
  nodes then show your name instead of the node id. Only when you press it; the program never
  repeats it by itself.

What goes out, as the Meshtastic firmware sends its own packets: a broadcast (to all nodes,
"^all") from your **node id**, with a random packet id, hop limit 3 (hop start 3, no ack
requested), the channel hash of the chosen channel, encrypted with the channel key (AES-CTR),
on the frequency of the decoder (the red line) with the radio of the preset: 250 kHz, SF11 /
SF9 / SF7, coding rate 4/5, sync word 0x2B, preamble 16. A short LongFast message takes about
0.5 s on air, a 200-byte one about 1.9 s. Direct (private, PKI) messages, acknowledgements,
positions and telemetry are not sent.

- **Node id**: your node number on the mesh ("!" and 8 hex digits). It is made once from your
  callsign (or at random when there is none) and kept in the settings window
  (**Node id (sending)**), where you can change it. Without a valid node id nothing is sent.
- While it is on air the window says "Sending..."; when it is out the window closes and the
  decoder text gets the line with "[sent, 0.5 s on air]". With the demo device the packet comes
  back through its loopback and is decoded as well (it shows "hops 0/3").

The safety rules, the **duty cycle** and the legal note are the same as for MeshCore (see
[MeshCore - Sending](MeshCore#sending-a-group-message)): transmitting must be on (Settings - Transmit), the
**TX power** is the one set last on the decoder screen, a packet longer than the **TX timeout** is refused,
one message at a time. The Meshtastic EU_868 channel 869.525 MHz lies in the licence-free
short-range-device band 869.4-869.65 MHz: at most 500 mW ERP and 10 % duty cycle (360 s of air
time per hour); the program counts the air time and refuses a packet that would exceed it. You
are responsible for following the rules where you transmit (an SDR is not a certified SRD
radio; a radio amateur licence does not cover 868 MHz).

### On the screen: Meshtastic message (TRANSMIT with a Meshtastic decoder)

![On the screen: Meshtastic message (TRANSMIT with a Meshtastic decoder)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_lora_send.png)

| No. | What | What it does |
|---|---|---|
| **1** | To | The channel: the preset's primary channel or one of your keys. |
| **2** | Message | Up to 200 bytes; the counter is at the right. |
| **3** | Radio | Frequency, preset, node id, power and the duty cycle left. |
| **4** | Announce name | Sends your node info (name) instead of a text. |
| **5** | Cancel / Send | Send transmits once (with the transmit rules: enabled, power, timeout). |

## Sending raw LoRa frames

With **LoRa (adjustable)** running, the same state line
(frequency, SF, bandwidth, sync word, duty cycle) appear, and **TRANSMIT** / **PTT** opens a
send window without a channel list: the typed text (UTF-8 bytes, at most 255) goes out as one
LoRa frame with an explicit header and a CRC, on the decoder's frequency (the red line), with
the decoder's **Spreading factor**, **Bandwidth** and **Sync word**, the **Coding rate** of the
settings window (default 4/5) and a preamble of 8 chirps. Nothing is added or encrypted. Once
sent, the decoder text gets "LoRa N bytes CR 4/x: text [sent, x s on air]"; with the demo
device the frame is also decoded back (hex and text).

The same safety rules and duty cycle apply (868.0-868.6 MHz, where the LoRaWAN channels are:
1 %, 36 s per hour; 869.4-869.65 MHz: 10 %). Do not send on a LoRaWAN network's channels what
its gateways would take for their own traffic.

## Settings

With a LoRa decoder running, the side tab **Settings** of the decoder view has **Settings...**. It opens a window
with only the settings of that decoder (on-screen keyboard for the text fields; **?** = this
page). **Close** saves them and starts the decoder again with them.

- **Meshtastic** (LongFast, MediumFast, ShortFast) - **Node id (sending)**: your node number,
  see [Sending](Decoders-LoRa#sending-meshtastic-messages). **Meshtastic channels (name:key;...)**:
  extra Meshtastic channels with their key as the Meshtastic app shows it (base64), e.g.
  Club:q83vASNFZ4mrze8BI0VniQ==; several separated by ";". Empty (default) = only the default
  channel. These channels are also offered when sending.
- **LoRa (adjustable)**: **Spreading factor** SF 7-12 (default 7); **Bandwidth** 62.5, 125
  (default), 250 or 500 kHz; **Sync word (hex)**: default 34 (public, LoRaWAN), 12 = private;
  **Coding rate (receiving: from each packet)**: for sending, default 4/5 (received frames carry
  their own).
- **MeshCore**: channels (known Belgian channels and your own), radio preset and region scopes,
  see [MeshCore](MeshCore#settings-window).
- **LoRa-APRS** and **LoRa-APRS 1200** have no settings of their own (fixed radio: SF, bandwidth,
  sync word); only the channel is chosen with **PRESET**.

## Limits

- Only one SF and bandwidth at a time: a Meshtastic network on another preset (LongSlow,
  LongModerate, ShortTurbo ...) or a non-default channel slot is not heard; for another
  frequency, type it with **Custom frequency...**.
- Bandwidths are limited to 62.5, 125, 250 and 500 kHz.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
