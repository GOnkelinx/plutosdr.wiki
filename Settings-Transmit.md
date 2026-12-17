Transmitting is protected: it must be allowed here and the transmit timeout always applies. The
power (**TX POWER** on the main screen) is remembered for each screen and each kind of radio.

## On the screen: Tab Transmit

![On the screen: Tab Transmit](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_tx.png)

| No. | What | What it does |
|---|---|---|
| **1** | Transmit allowed | Must be on before anything can be transmitted. |
| **2** | Transmit timeout | The transmitter stops by itself after this time. |
| **3** | Repeater shift | The difference between your transmit and receive frequency. |
| **4** | FM deviation | 2.5 kHz for narrow channels, 5 kHz for wide ones. |
| **5** | Microphone | Which microphone is used. |
| **6** | Microphone gain | Speak: the bar below shows the level. Keep it out of the end. |
| **7** | Speech compressor | More punch in SSB. |

## Transmitting

- **Transmit allowed**: off (default) = the PTT does nothing and shows a message. Switching it
  off during a transmission stops it.
- **Transmit timeout**: 1, 2, 3 (default), 5 or 10 minutes; the transmitter switches off after
  this time.
- **Repeater shift (transmit)**: None, -600 / +600 kHz (2 m), -1.6 / +1.6 MHz, -7.6 / +7.6 MHz
  (70 cm), or **Custom...** to type any offset (TX - RX, with - for a negative shift). The
  transmit frequency is shown as an orange line in the spectrum. **REV** on the main screen
  swaps the input and output frequency. Tapping the TX box on the main screen types the
  transmit frequency itself.
- The **CTCSS tone** is on the main screen: mode FM, tap **SQL** ([Squelch](Transceiver#squelch)).
- **FM deviation**: 2.5 kHz (default, 12.5 kHz channels) or 5 kHz (25 kHz channels).

## Microphone

- **Microphone**: None or one of the sound inputs of the computer (a USB headset, a Bluetooth
  headset in headset mode). The choice is remembered.
- **Microphone gain**: 0 to 400 %, default 100 %. The bar below shows the level of the
  microphone live: speak normally and keep the peaks below the end of the bar.
- **Speech compressor (USB/LSB)**: off by default. Raises the average power of SSB speech for
  the same peak power.
- **Compression**: 0 to 20 dB, default 10 dB.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
