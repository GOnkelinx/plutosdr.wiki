The MeshCore settings are in their own window: start the MeshCore decoder (MODE - LoRa -
MeshCore) and tap **Settings...** in the side tab **Settings** of the decoder view. The window shows only the MeshCore
settings; **Close** saves them and restarts the decoder with them. Besides receiving, the
program can send a text message to a group channel (part "Sending a group message" below); it
sends nothing else (no adverts, no repeating).

The MeshCore frequency is the channel: it changes with **PRESET** (a preset or **Custom
frequency...**) or with the frequency in this settings window, it is remembered and the red line
goes there when MeshCore is chosen. The tuning knob, the mouse wheel and taps in the spectrum /
waterfall still move the red line, but the decoder only listens around it: go back to the channel
with **PRESET** to decode.

Belgian references (type them in a browser):

- meshwiki.radio-actief.be/index.php/MeshCore/ConfigureCompanion (companion settings)
- meshwiki.radio-actief.be/index.php/MeshCore/RegioScopes (region scopes)
- meshwiki.radio-actief.be/index.php/MeshCore/LijstVanRegios (list of regions)
- meshcore.radio-actief.be/meshcore-regio-en-scope/

## On the screen: MeshCore

![On the screen: MeshCore](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_meshcore.png)

| No. | What | What it does |
|---|---|---|
| **1** | Nodes | The stations and repeaters heard. |
| **2** | Settings | Lip of the page with channels, radio settings and region. |
| **3** | TX POWER | Transmit power for messages. |
| **4** | Status | Frequency, region and how much transmit time is left this hour. |
| **5** | Messages | The received text. |
| **6** | TRANSMIT message | Write and send a group message. |

## Receiving

The decoder needs the same frequency, bandwidth and spreading factor as the network (part
[Radio](MeshCore#radio)); the coding rate is read from every packet. It works on the radio
signal itself (IQ, as wide as the LoRa bandwidth): the audio spectrum is hidden and the speaker stays
silent. One line per packet, with the UTC time at the start and at the end the hops (", 2 hops", with
the path hash size when it is larger than 1 byte), the region scope (see [Region scopes](MeshCore#region-scopes))
and "[SNR x dB, +y kHz]":

- **advert**: a node announces itself: name, role (chat, repeater, room server, sensor) and the first
  8 hex digits of its public key, with its position when it sends one.
- **[channel] text**: a group message on a channel you have (Public, a ticked known channel or an own
  channel), with the sender's name as part of the text ("ON4XYZ: hello"); "group data" for data on a
  channel.
- **group message, unknown channel 0x..**: a group message of a channel you do not have (the number is
  the first byte of the channel's key hash).
- Other packets with their kind and size: private message, request, response, path, ack, trace,
  anonymous request ...; for a private message, request, response and path also the first byte of the
  receiver > sender keys ("3a > c1"). Private messages cannot be read (they are encrypted per pair of nodes).
- "LoRa N bytes, CRC error": a damaged packet (counted in the status line).

The **node table** above the text lists every node that sent an advert or a packet: **Node** (the key
digits), **Name**, **Heard** (last time), **SNR** and **Position / info** (role, position). The status
line counts packets, nodes, CRC errors, packets hidden by the scope filter and the SNR of the last
packet.

## Settings window

**Settings...** (side tab **Settings**) opens the window with, from top to
bottom: the known channels, own channels, radio and region scopes (below). The text fields use
the on-screen keyboard (or a real keyboard); the frequency also has a **Keypad**. **?** opens
this page, **Close** saves everything and restarts the decoder.

## Channels

The channel list used for receiving and in the send window is: **Public** (always), then the
ticked known channels, then your own channels. A channel that appears twice is listed once.

**Known channels (Belgium)**: the hashtag channels used in Belgium (MeshWiki radio-actief.be,
page MeshCore/Kanalen). Tick the ones you want; each has its purpose next to it:

- **#bemesh**: all of Belgium (on by default)
- **#radionoodnet**: RadioNoodNet emergency communication (on by default)
- **#bot**: bots (set your own province as region) (on by default)
- **#test**: testing (set your own province as region) (on by default)
- **#mc-radar**: coverage measurement (MeshMapper)
- **#wardriving**: wardriving
- **#coredrive**: coverage drives (CoreDrive)
- **#radio-actief**: Radio-Actief members (Flanders) (on by default)
- **#73sbe**: 73s.be friends (Flanders) (on by default)
- **#b-stby**: noodcommunicatie.be test, 3rd Sunday of the month 21:00 (on by default)
- **#hamradio**: radio amateurs (on by default)
- **#nerdland**: Nerdland
- **#oostende**: Ostend
- **#brugge**: Bruges
- **#ON0WV**: Thursday evening round of ON0WV (capitals as written)
- **#bruxelles**: Brussels (French)
- **#brussels**: Brussels (Dutch and other languages)
- **#gent**: Ghent
- **#antwerpen**: Antwerp
- **#limburg**: Limburg

**Own channels** - **Channels (#hashtag or name:key; ...)**: more channels, separated by ";".
**Add #channel** puts "; #" at the end of the field and opens the keyboard: type the name.

- **#name**: a public hashtag channel. Its key is made from the name itself (SHA-256 of the
  name with the #, first 16 bytes, as the MeshCore apps do), so no key is needed. Hashtag
  names are case-sensitive: "#ON0WV" and "#on0wv" are different channels.
- **Name:key**: a private channel with its key as base64 (as the app shows it) or 32/64 hex
  digits, for example Club:7Wr3Uq0wCh2n9VtYk1xQdA==.

## Radio

- **Radio preset**: the suggested settings published by MeshCore (api.meshcore.nz). Choosing
  one fills in frequency, bandwidth, spreading factor, coding rate and, when the preset has
  one, the path hash size. **Custom** = the fields do not match a preset.
- Belgium uses **EU/UK (Narrow)**: 869.618 MHz, 62.5 kHz, SF 8, CR 8. Many companion builds
  start with CR 5: the Belgian wiki says to check it. For receiving the coding rate does not
  matter: every LoRa packet carries it in its header.
- **Frequency (MHz)**: type it in the field, or tap **Keypad** and enter the number with its
  unit (MHz, kHz ...). With the keypad the red line moves there at once when the MeshCore
  decoder is running. The frequency is also the first choice under the **PRESET** key.
- **Bandwidth**, **Spreading factor**: the receiver's LoRa settings (62.5, 125, 250, 500 kHz;
  SF 7 to 12). They must match the network.
- **Coding rate (receiving: from each packet)**: stored with the preset (4/5 to 4/8) and used for
  sending; the receiver reads it from each packet.
- **Path hash size**: 1, 2 or 3 bytes per repeater in a packet's path (2 bytes = max 32 hops).
  The Belgian advice is 2 bytes, but only once the repeaters around you use it (firmware
  1.16 or later): older repeaters drop packets with larger hashes. A sent message uses this
  size; received packets show their own ("2 hops (2-byte path hashes)").

## Region scopes

A companion can attach a region (scope) to a flood message; repeaters then forward it only
when they allow that region. Since 1 August 2026 Belgian repeaters limit messages without a
scope (flood.max.unscoped 3; repeaters on the coast drop them), and direct messages are
unscoped by default. That is why the companion setting **Default Region Scope = be** matters.

The packet does not carry the name: it carries a 2-byte code made from the region name and
the packet itself. The decoder computes the code for every name in the list and shows the
name that fits: ", scope be-vli". A code that fits no name is shown as ", scope code 1A2B
(unknown region)"; add the region to the list to see its name. Packets without a scope get no
mention.

- **Region scopes (name:parent; ...)**: the names to recognise, each with its parent, for
  example "be; be-vli:be; bekrn:be-vli". A name without a parent is at the top. Free names are
  allowed (also local ones like bekrn). Names are case-sensitive: use lowercase. The list is
  shown below the field as a tree.
- **Belgian region list - Restore**: puts back the Belgian list:
  eu > bx > be, nl, lu; eu > de, fr; be > be-vlg, be-wal, be-bru;
  be-vlg > be-van (Antwerpen), be-vbr (Vlaams-Brabant), be-vli (Limburg),
  be-vov (Oost-Vlaanderen), be-vwv (West-Vlaanderen);
  be-wal > be-wbr (Waals-Brabant), be-wht (Henegouwen), be-wlg (Luik), be-wlx (Luxemburg),
  be-wna (Namen).
- Repeaters match the exact name only: a repeater that allows be-vbr does not forward be-vov.
  The parents only order the list and serve the "sub-regions" filter below.
- **Default region scope**: your home region, chosen from the names in the list, normally **be**
  (as the companion's Default Region Scope); **\* (none)** = no scope. Used by the filter and by a
  sent message.
- **Show packets**:
  - **All**: every packet.
  - **Default scope and its sub-regions**: only packets scoped to the default scope or a
    region below it in the tree (with be: be, be-vlg, be-vli ...).
  - **Default scope, sub-regions and unscoped**: the same plus packets without a scope.
  - **Known scopes only**: packets whose scope is in the list.
  Hidden packets are counted in the decoder status ("3 hidden (scope filter)"); adverts still
  update the node list. A sent message carries the default region scope.

## PRESET key

With a decoder running, PRESET lists its presets. For MeshCore these are the region presets of the
MeshCore apps (EU/UK (Narrow), EU/UK (Long Range), ..., USA/Canada, Australia, New Zealand): a tap sets
frequency, bandwidth, SF and CR together, and also simplex, no CTCSS / DCS and the squelch open.
Settings that match no preset are listed first as **Own setting**. **Custom frequency...** at the end opens the keypad to type any frequency; for
MeshCore that frequency is also stored as the MeshCore frequency.

## Sending a group message

With the MeshCore decoder running, the decoder view shows a line: frequency, radio, scope and the
duty cycle left this hour. The transmit power is the **TX POWER** tile, as on the main screen. The speaker / headset stays silent with MeshCore: the decoder works on the radio
signal itself, the audio of the channel would only be noise and chirps.
There is no PTT with MeshCore (and the other LoRa decoders): speech on a LoRa channel makes no
sense and the 868 MHz band has a duty cycle. A tap on the **TRANSMIT** / **PTT** soft key opens
the send window; PTT from a controller (RC-28) or headset button is refused.
The **TRANSMIT** / **PTT** soft key opens the send window:

- **Channel** (the list next to the title; it scrolls when it is long): Public, the ticked
  known channels and your own channels (see Channels above). The last one used is remembered.
- **Text**: type with the on-screen keyboard or a real keyboard. **Enter** (or the check
  mark of the on-screen keyboard) sends, like **Send**; **Cancel** closes without sending.
- The counter shows the bytes of the whole line "CALLSIGN: text" against MeshCore's limit of
  160 bytes (accented letters and emoji take 2 to 4 bytes); longer text is cut off.
- The sender name is your **callsign** (Settings - Station); without one nothing is sent.

The message goes out once, as a flood packet, on the frequency shown (the red line: the MeshCore frequency,
unless you tuned elsewhere on the waterfall), with the bandwidth, spreading
factor and coding rate of the part Radio of the settings window (sync word 0x12, preamble 16), with the
**Default region scope** and the **path hash size**. While it is on air the window says
"Sending..."; when it is out the window closes and the decoder text gets the line with
"[sent, 0.6 s on air, scope be]". With the demo device the message comes back through its
loopback and is decoded as well. A refusal or error shows in red in the window and in the
status line.

Safety: the same rules as the microphone and the transmit apps.

- Transmitting must be switched on (Settings - Transmit) and the device must be able to
  transmit; with a measuring instrument open nothing is sent.
- It is sent with the **TX power** slider, which remembers its value for the decoder screen: at 0 % hardly
  anything goes out. Set the power before sending.
- A message longer than the **TX timeout** is refused; the timeout also stops it.
- During a message PTT and the transmit apps are refused, and a message is refused while
  they transmit. One message at a time.
- With a transverter profile the frequency is mapped like any transmission; a QO-100 profile
  refuses everything outside the uplink.

**Duty cycle.** In the EU the 869.4-869.65 MHz band (where the MeshCore EU/UK preset sits) is a
licence-free short-range-device band: at most 500 mW ERP and at most 10 % duty cycle, that
is 360 s of air time per hour. The program adds up the air time of every message per rolling
hour (computed from the LoRa settings and the length) and refuses a message that would exceed
the limit, with how long to wait. The same is done for 868.0-868.6 MHz (1 %) and 868.7-869.2
MHz (0.1 %). The count starts at zero when the program starts. Other frequencies (433 MHz,
outside Europe) are not limited by the program.

Legal: you are responsible for following the rules where you transmit (frequency, power,
antenna gain, duty cycle; outside the EU other rules apply). An ADALM-Pluto or another SDR
is not a certified SRD radio, and its output contains spurious signals: use a filter and keep
the power low. A radio amateur licence does not cover 868 MHz.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
