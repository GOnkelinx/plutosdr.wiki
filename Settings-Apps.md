The transmit apps: CW keyer, FT8 / FT4 QSO and the WSPR beacon. They transmit only when
transmitting is allowed (tab Transmit); the TX timeout applies. Tap the value next to a
slider to type it on the keypad.

## On the screen: Tab Apps

![On the screen: Tab Apps](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_apps.png)

| No. | What | What it does |
|---|---|---|
| **1** | Key | Straight key or paddle. |
| **2** | Iambic mode | A or B. |
| **3** | Speed | In words per minute. |
| **4** | Dash/dot ratio | Normal is 3. |
| **5** | Pitch | The tone you hear. |
| **6** | Sidetone volume | How loud you hear your own keying. |

## CW keyer

In CW mode the main screen has a keyer pop-up with the memories and paddle buttons; a paddle
can also be a button of a controller (tab Controls).

- **Key**: Straight key, Iambic or Iambic reversed (dot and dash swapped).
- **Iambic mode**: A or B (B adds one element after both paddles are released).
- **Speed**: 5-50 WPM, default 15.
- **Dash/dot ratio**: 2.5-4.5, default 3.0.
- **Pitch**: 400-1200 Hz, default 700 Hz: the tone of the sidetone and the offset of the CW
  signal.
- **Sidetone volume**: 0-100 %, default 30 %.
- **Hang time (QSK)**: 0-1000 ms, default 100 ms: how long the transmitter stays on after the
  last element.
- **Practice (do not transmit)**: only the sidetone, nothing is transmitted.
- **Beacon: pause**: 10, 30, 60 or 120 s between the repeats of a memory sent as a beacon.
- **Memory 1** to **Memory 8**: texts to send. &lt;MYCALL>, &lt;MYLOC>, &lt;CALL>, &lt;RST>, &lt;NAME> ...
  are filled in when sending (own callsign and locator from tab Station).

## FT8 / FT4

- **Transmit frequency (audio)**: 300-2700 Hz, default 1325 Hz: where in the passband the
  own signal is sent.
- **Hold frequency**: on (default) = keep the own transmit frequency when answering; off =
  transmit on the frequency of the other station.
- **Answer and continue automatically**: on (default) = the QSO goes on by itself (report,
  RR73, 73).
- **Max. repeats**: 1-20, default 6: a message without answer is sent this many times.
- **CQ modifier (DX, EU, POTA ...)**: up to 4 characters after CQ, e.g. CQ DX; empty = none.

Finished QSOs are written to the log file log.adi (ADIF) in the settings folder.

## WSPR beacon

- **Transmit**: Receive only (default), every period, or 1 in 2, 3, 5 or 10 periods of 2
  minutes.
- **Reported power**: 0-37 dBm (1 mW to 5 W), default 23 dBm. This is only text in the
  message; the real power is set with **TX POWER**.
- **Transmit frequency (audio)**: 1405-1595 Hz, default 1500 Hz (the WSPR band is 200 Hz
  wide around 1500 Hz).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
