Three helpers that transmit for you: the CW keyer with memories and a beacon, the FT8/FT4
QSO list and the WSPR beacon. They follow the same safety rules as the PTT key: transmitting
must be enabled in Settings > Transmit, the power is the **TX POWER** tile (remembered) and the transmit timeout applies. Their options are in the side panel, page **Settings** (CW mode, or the FT8/FT4 or WSPR decoder).

## CW keyer

In CW mode the soft key **CW KEYER** (instead of SPECTRUM, or TEXT in the decoder view)
opens the keyer:

- **M1** to **M8**: the eight memories with the start of their text (grey = empty). **Tap** =
  send the memory once; **long press** = repeat it as a beacon, with the pause set in the
  options between the repeats.
- **Stop**: stops a memory or beacon that is being sent.
- The key: with a straight key one large **KEY** button (pressed = key down); with iambic
  keying two paddles, **DIT** and **DAH**. Hold them like real paddles.
- The status line shows "Sending: ..." with the text still to go, "Beacon: ...", "Beacon
  waits." between two repeats, "Key down" or "Ready".

Closing the keyer releases the paddles. A controller button can also be a dit or dah
paddle (Settings > Controls). The keyer only works in CW mode.

### On the screen: CW KEYER

![On the screen: CW KEYER](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_cwkeyer.png)

| No. | What | What it does |
|---|---|---|
| **1** | M1 to M8 | Tap = send this memory, hold = repeat it as a beacon. Fill them in on the Settings page of the panel. |
| **2** | Stop | Stops sending at once. |
| **3** | KEY | Key by hand: down as long as you press it. |

## FT8 and FT4

With the FT8 or FT4 decoder the text area becomes a list of decoded messages: UTC time,
SNR in dB, time offset in s, audio frequency in Hz and the message. Green = a CQ call, red
= a message to you, grey = your own transmissions.

- **Tap a station** in the list to answer it; the program then goes through the QSO (report,
  RR73, 73) when automatic answering is on.
- **CQ**: call CQ (with the CQ modifier from the options).
- **TX off** / **TX on**: transmitting for FT8/FT4 on or off (red = on), like "Enable Tx"
  in WSJT-X. Off also stops a transmission; the messages are still prepared but not sent.
- **Stop**: stops the transmission at once and clears the queued message.
- The line above the list shows the next transmission (even or odd period, repeats left),
  the progress while sending, or the station you are working.

A completed QSO is written to **log.adi** (ADIF) in the settings folder, with your callsign
and locator from Settings > Station.

## WSPR beacon

With the WSPR decoder a **Beacon on** / **Beacon off** button appears above the text. The
beacon sends your callsign, locator (4 characters) and the reported power in the periods
chosen in the options; the line under the button shows how often it sends, how many times
it has sent and why a period was skipped. Before it starts, choose how often it transmits
(side panel, page **Settings**) and fill in callsign and locator (Settings > Station).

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
