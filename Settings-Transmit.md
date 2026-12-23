Transmitting is protected: it must be allowed here and a transmit timeout applies (DATV: can be set to never). The
power (**TX POWER** on the main screen) is remembered for each screen and each kind of radio.

## On the screen: Tab Transmit

![On the screen: Tab Transmit](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_tx.png)

| No. | What | What it does |
|---|---|---|
| **1** | Transmit allowed | Must be on before anything can be transmitted. |
| **2** | Transmit timeout | The transmitter stops by itself after this time. |
| **3** | Transmit timeout DATV | For DATV and QO-100 DATV instead of the line above: Never up to 24 h. |
| **4** | Repeater shift | The difference between your transmit and receive frequency. |
| **5** | Microphone | Which microphone is used. |
| **6** | Microphone gain | Speak: the bar below shows the level. Keep it out of the end. |

## Transmitting

- **Transmit allowed**: off (default) = the PTT does nothing and shows a message. Switching it
  off during a transmission stops it.
- **Transmit timeout**: 1, 2, 3 (default), 5 or 10 minutes; the transmitter switches off after
  this time. Not for DATV and QO-100 DATV: they have their own line below.
- **Transmit timeout DATV**: for DATV and QO-100 DATV only: **Never** (default) or 5 minutes up to
  24 hours. Taken over the next time the DATV screen opens.
- **Repeater shift (transmit)**: None, -600 / +600 kHz (2 m), -1.6 / +1.6 MHz, -7.6 / +7.6 MHz
  (70 cm), or **Custom...** to type any offset (TX - RX, with - for a negative shift). The
  transmit frequency is shown as an orange line in the spectrum. **REV** on the main screen
  swaps the input and output frequency. Tapping the TX box on the main screen types the
  transmit frequency itself.
- The **CTCSS tone** is on the main screen: mode FM, tap **SQL** ([Squelch](Transceiver#squelch)).

## Microphone

- **Microphone**: None or one of the sound inputs of the computer (a USB headset, a Bluetooth
  headset in headset mode). The choice is remembered.
- **Microphone gain**: 0 to 100 % with the gain in dB (1 % = -28 dB, 70 % = 0 dB = the default,
  100 % = +12 dB). The same setting as the microphone slider in the
  [Volume window](Transceiver#volume). The bar below shows the level of the microphone live: speak
  normally and keep the peaks below the end of the bar.
- **Speech compressor (USB/LSB)**: off by default. Raises the average power of SSB speech for
  the same peak power.
- **Compression**: 0 to 20 dB, default 10 dB.

## Voice (FM, AM, USB, LSB)

- **Microphone EQ (presence boost at 2 kHz)**: off by default. Lifts the speech frequencies
  around 2 kHz, for a clearer voice. **Presence boost**: 0 to 12 dB, default 6 dB.
- **ALC (SSB peak limiter, against splatter)**: on by default. Follows the envelope of the
  signal and holds the peaks below full power, so an SSB signal does not splatter onto the
  neighbouring channels.
- **Roger beep**: Off (default), Beep, Two tones or K (Morse), sent at the end of each
  transmission.
- **VOX threshold (microphone level)**: -60 to 0 dBFS, default -30 dBFS. VOX itself is switched
  on in the [Volume window](Transceiver#volume) and is off after every start.
- **VOX hold time**: 0.3 to 2 s, default 0.8 s: how long the transmitter stays on after you
  stop speaking.
- **Voice memory: pause between repeats**: 5 to 60 s, default 10 s.

### On the screen: Tab Transmit, further down: voice

![On the screen: Tab Transmit, further down: voice](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_tx_low.png)

| No. | What | What it does |
|---|---|---|
| **1** | Microphone EQ, ALC | Presence boost at 2 kHz; SSB peak limiter against splatter. |
| **2** | Roger beep | A tone at the end of transmitting. |
| **3** | VOX | Transmit on the voice: threshold and hold time. |
| **4** | Voice memory | Pause between repeats of a voice message. |

## Voice memories

**VOICE** (soft key, FM, AM, USB, LSB) opens 8 memories of up to 60 seconds. Transmit must be
allowed.

- **Tap** a memory: send it once. **Long press**: repeat it, with the pause set above, until
  **Stop** or the PTT.
- **Record**: tap Record, then a memory, speak, and tap the memory again to keep it. Long press
  a memory while Record is on = delete it.
- **Listen**: tap Listen, then a memory: it plays on the speaker or headset; nothing is sent.
- **Name**: tap Name, then a memory, and type a name (up to 16 characters).
- **Import**: a WAV file from a USB stick (on the PC: a removable drive). Choose the file, then
  the memory. It is brought to a standard level and cut at 60 seconds; a memory without a name
  takes the file name.
- **Microphone (recording)** and **Speaker (listening)**: own levels for this window, each with
  an LED meter; they do not change the levels elsewhere in the program.

The memories are WAV files (16 kHz, 16 bit, mono) in the folder `voice` of the settings folder.

### On the screen: VOICE: voice memories

![On the screen: VOICE: voice memories](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_voice.png)

| No. | What | What it does |
|---|---|---|
| **1** | Memories | Tap = send once, long press = repeat. Name and length are shown. |
| **2** | Stop, Record, Listen, Name, Import | Stop sending; record into a memory; play a memory on the speaker; name a memory; import a WAV file from a USB stick. |
| **3** | Microphone (recording) | Own recording level of this window, with a meter. |
| **4** | Speaker (listening) | Own listening volume of this window, with a meter. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
