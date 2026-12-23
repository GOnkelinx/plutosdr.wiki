Part of the [digital modes overview](Digital-modes). List group **Pagers**.

## POCSAG

POCSAG (ITU-R M.584) is the paging code of most pager networks and of the radio amateurs' DAPNET.
The decoder listens at 512, 1200 and 2400 Bd at the same time: the bit rate never has to be chosen.
Own implementation, in every build. Receive only.

- **Mode**: **FM** (narrow) is set when the decoder is chosen. The decoder takes the signal straight
  from the FM discriminator, before the audio filter and the squelch.
- **Frequencies**: 439.9875 MHz (DAPNET, amateur), 466.075 and 466.230 MHz (commercial networks in
  Germany), 169.650 MHz. Put the red line on the channel.
- **One line per message**: time (UTC), bit rate, address (RIC) / function (0-3), then the text.
  Function 0 is shown as **numeric** (digits), the others as **alpha** (text); when one reading is
  empty, the other is shown. **tone only** = an address without a message. "(n bits corrected)": the
  error correction repaired bits; "?" marks a part that could not be read.
- **Status line**: "no pages", "receiving 1200 Bd" while a transmission is coming in, or the number of
  messages and the bit rate of the last one.
- Messages to others are private in many countries: listening may be allowed, passing them on is not.

## FLEX

FLEX is the other big paging code; the Dutch emergency services' P2000 network uses it on
169.650 MHz, the North American paging networks around 929-932 MHz. The decoder reads all speeds:
1600 bps (2-level FSK), 3200 bps (2- or 4-level) and 6400 bps (4-level); each frame announces its own
speed. Own implementation, in every build. Receive only.

- **Mode**: **FM** (narrow), straight from the FM discriminator as for POCSAG. Put the red line on
  the channel.
- **One line per message**: time (UTC), speed (for example **1600/2** = 1600 bps, 2 levels), the
  phase (A-D: the parallel channels of the faster speeds), the capcode(s), then the text. The same
  message to several capcodes in one frame (P2000 does this all the time) is one line with all
  capcodes. **alpha** = text, **numeric** = digits, **tone only** = a capcode without a message,
  **binary** = data words in hexadecimal. "(continues)": the message goes on in a later frame. "?"
  marks words that could not be read.
- **Status line**: "no pages", "receiving 1600/2" while a frame comes in, "n frames, no pages"
  (frames heard, none with a message), or the number of messages and the speed of the last one.
- Not decoded: secure messages and the network's instruction pages; a message in fragments is shown
  fragment by fragment.
- Messages to others are private in many countries: listening may be allowed, passing them on is not.

## EFR teleswitch

EFR (Europäische Funk-Rundsteuerung) switches tariffs, street lights, heat pumps and similar loads by
radio from DCF49 (129.1 kHz), HGA22 (135.6 kHz) and DCF39 (139.0 kHz): FSK 200 Bd, 340 Hz shift. Tune
in USB 1 kHz below the carrier (**PRESET**: 128.1, 134.6 and 138.0 kHz). Each telegram is shown once (they are sent twice) with message number,
address and type: time telegram (address 0000), precise time (2000, encrypted), probably weather data
(200C-201F), text/identification, or a switching command; the data bytes are shown in hex because
the user protocols (Versacom, Semagyr-TOP) carry no identifier. LF reception needs an upconverter, a
LimeSDR or an RTL-SDR in direct sampling mode (the Pluto and HackRF do not go that low).

The pager decoders have no settings.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
