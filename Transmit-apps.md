Three helpers that transmit for you: the CW keyer with memories and a beacon, the FT8/FT4
QSO list and the WSPR beacon. They follow the same safety rules as the PTT key: transmitting
must be enabled in Settings > Transmit, the power is the **TX POWER** tile (remembered) and the transmit timeout applies. Their options are in the side panel, page **Settings** (CW mode, or the FT8/FT4 or WSPR decoder).

## CW keyer

In CW mode the keyer is the page **Keyer** of the [side panel](Transceiver#side-panel). The soft key
**CW KEYER** (instead of SPECTRUM, or TEXT in the decoder view) opens and closes that page; under
its name it says "memories", or "sending" while a memory goes out. The keyer of the radio view
starts with the panel closed.

- **M1** to **M8**: the eight memories with the start of their text (two per row in the panel).
  An empty memory is grey and cannot be tapped. **Tap** = send the memory once; **long press** =
  repeat it as a beacon, with the pause set in the options between the repeats (a message says
  "CW beacon: memory 3 is repeated (Stop = end)"). A memory that cannot be sent gives a message
  with the reason ("Nothing to send", transmitting off ...).
- **Stop**: stops a memory or beacon that is being sent.
- The key: with a straight key one large **KEY** button (pressed = key down); with iambic
  keying two paddles, **DIT** and **DAH**. Hold them like real paddles.
- The status line shows "Sending: ..." with the text still to go, "Beacon: ...", "Beacon
  waits." between two repeats, "Key down" or "Ready". Under it a short reminder: transmit must be
  enabled, the power is **TX POWER**.

Leaving CW mode releases the paddles. A controller button can also be a dit or dah
paddle (Settings > Controls). The keyer only works in CW mode.

### On the screen: CW KEYER

![On the screen: CW KEYER](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_cwkeyer.png)

| No. | What | What it does |
|---|---|---|
| **1** | M1 to M8 | Tap = send this memory, hold = repeat it as a beacon. Fill them in on the Settings page of the panel. |
| **2** | Stop | Stops sending at once. |
| **3** | KEY | Key by hand: down as long as you press it. |

## FT8 and FT4

With the FT8 or FT4 decoder the text area on the page **Decoder** of the side panel becomes a list
of decoded messages (the audio scope is hidden to make room; the waterfall shows the signals): UTC
time (hhmmss), SNR in dB, time offset in s, audio frequency in Hz and the message. Green = a CQ
call, red = a message to you, grey text = your own transmissions. The list keeps the last 100
messages and scrolls to the newest.

- **Tap a station** in the list to answer it; the program then goes through the QSO (report,
  RR73, 73) when automatic answering is on.
- **CQ**: call CQ (with the CQ modifier from the options).
- **TX off** / **TX on**: transmitting for FT8/FT4 on or off (red = on), like "Enable Tx"
  in WSJT-X. Off also stops a transmission; the messages are still prepared but not sent.
- **Stop**: stops the transmission at once and clears the queued message.
- The line above the list shows:
  - "TX 40%: ..." with the message, while sending;
  - "Next TX (even, 3x left): ..." with the next message, the period (even or odd) and the repeats
    left, followed by "- TX is off" when **TX off** is chosen;
  - "QSO with CALL GRID" while you work a station;
  - otherwise "Tap a station to answer, or CQ (TX on 1325 Hz)".

A completed QSO is written to **log.adi** (ADIF) in the settings folder and to the logbook in the
settings database, with your callsign and locator from Settings > Station. A message says "QSO
logged: CALL"; "Log not written: ..." when the file could not be written.
Changing to another decoder stops FT8/FT4 transmitting.

## WSPR beacon

With the WSPR decoder a **Beacon on** / **Beacon off** button appears above the text (red while
the beacon is on). The beacon sends your callsign, locator (4 characters) and the reported power in
the periods chosen in the options. The line under the button shows:

- with the beacon off: "Beacon off. Transmit: ..." with how often it would transmit;
- while sending: "TX 40%: ... on 1500 Hz";
- otherwise "Beacon on: 1 in 5 periods, sent 3 times", and why a period was skipped.

Before it starts, choose how often it transmits (side panel, page **Settings**; with **Receive
only** the button only says so) and fill in callsign and locator (Settings > Station; without them
the button says so too). Changing to another decoder stops the beacon.

## Options (side panel, page Settings)

In CW mode, or with the FT8/FT4 or WSPR decoder, the side panel has a page **Settings**. A text
field (a memory, the CQ modifier) opens the keyboard when tapped.

CW keyer:

- **Key**: Straight key, Iambic or Iambic reversed (paddles swapped). Default straight key.
- **Iambic mode**: A or B.
- **Speed**: 5 to 50 WPM, default 15.
- **Dash/dot ratio**: 2.5 to 4.5, default 3.0.
- **Pitch**: 400 to 1200 Hz, default 700 Hz.
- **Sidetone volume**: 0 to 100 %, default 30 %.
- **Hang time (QSK)**: 0 to 1000 ms, how long the transmitter stays on after the last
  element; default 100 ms.
- **Practice (do not transmit)**: you hear the sidetone, nothing is transmitted.
- **Beacon: pause**: 10, 30, 60 or 120 s between beacon repeats.
- **Memory 1** to **Memory 8**: up to 60 characters each. **&lt;MYCALL>** and **&lt;MYLOC>** are
  replaced by your callsign and locator; prosigns such as &lt;AR>, &lt;SK> and &lt;KN> are sent as
  one sign. The other macros (&lt;CALL>, &lt;RST>, &lt;NAME> ...) have no value yet: a memory that
  uses one is not sent.

FT8 / FT4:

- **Transmit frequency (audio)**: 300 to 2700 Hz, default 1325 Hz.
- **Hold frequency**: on = answer on your own transmit frequency, off = on the frequency of
  the other station (on by default).
- **Answer and continue automatically**: answer stations that call you and follow the
  exchange (on by default).
- **Max. repeats**: 1 to 20, how often the same message (CQ, report) is sent before the
  program gives up (default 6).
- **CQ modifier**: up to 4 characters after CQ (DX, EU, POTA ...); empty = none.

WSPR beacon:

- **Transmit**: Receive only, Every period, or 1 in 2, 3, 5 or 10 periods. Default receive only.
- **Reported power**: 0 to 37 dBm, default 23 dBm (200 mW). This is only text in the
  message; the real power is the TX POWER tile.
- **Transmit frequency (audio)**: 1405 to 1595 Hz, default 1500 Hz.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
