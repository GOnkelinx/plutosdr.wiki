Part of the [digital modes overview](Digital-modes). List group **CW**.

## CW

Morse code (A1A, on/off keyed carrier) turned into text. The decoder is the CW decoder of the
Xiegu X6100 (x6100_gui): it follows the speed of the sender by itself and prints the letters
as they come in.

- **Mode**: choosing the decoder sets **CW**. In CW mode the red line is the signal itself
  (heard as a 700 Hz tone) and the receive filter is about 500 Hz wide.
- **Tuning**: tap the signal in the waterfall so the red line sits on it (the hint says
  so when the decoder starts). The decoder listens to a narrow channel around the red line
  only, so a station next to it does not disturb it. Fine-tune with the knob or the digits
  until the status shows a steady tone.
- **Frequencies**: no fixed list (**PRESET** says "No fixed frequencies for this
  decoder"). Use the CW parts of the bands, for example 3.510-3.560, 7.000-7.040,
  10.100-10.130 or 14.000-14.070 MHz; a long press on the frequency at the top opens the
  keypad to type one.
- **Status line**: the measured speed and tone, for example "18 WPM  702 Hz".
- **View**: the audio spectrum 0-4 kHz and the decoded text. **TEXT** becomes **CW KEYER**
  in CW mode: see [CW keyer](Transmit-apps#cw-keyer) to send. The side panel has a page **Keyer** with
  the keyer's keys (memories, paddles, beacon) next to the page **Decoder** with the text, and a page
  **Settings** with the keyer settings.

## Settings

The CW decoder has no settings of its own: speed and tone are measured from the signal. The
keyer settings (speed, pitch, memories) in the side panel, page **Settings** only affect sending, see
[CW keyer options](Transmit-apps#options-side-panel-page-settings).

## Limits

- Needs liquid-dsp: the Windows build made with Visual Studio has no CW decoder (the MSYS2
  and Raspberry Pi builds have it).
- Hand-sent Morse with uneven spacing gives more errors than machine-sent Morse; very weak
  signals or two stations on the same frequency give random letters.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
