Settings (gear wheel) - tab **Test**: checks whether what is connected works. Nothing is transmitted.

**Test everything** runs the tests that need no help, and the microphone. Each line can also be tested
on its own. Green = works, orange = needs attention, red = does not work, grey = not present. The
results also go into the service log (tab Service), so an exported log shows them.

## On the screen: Tab Test

![On the screen: Tab Test](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_test.png)

| No. | What | What it does |
|---|---|---|
| **1** | Test everything | Start here when something does not work. |
| **2** | Radio: Test | Does the radio deliver its samples? |
| **3** | Speed: Test | Is the USB or network connection fast enough? |
| **4** | Play a tone | Do you hear something? |
| **5** | Record 4 s | Does the microphone work? |
| **6** | Try | Test the touch screen, the knob and the keys. |

## Radio and sound

- **Radio (receive)**: counts for 2 seconds whether all samples of the radio arrive. Without a radio:
  demo signals.
- **Radio (speed of the connection)**: receives faster and faster until samples get lost, about 10
  seconds. It shows how much the USB or network connection can carry and how much the program needs, the
  longest pause between two blocks, and how long retuning takes. There is no sound meanwhile. Only
  receiving is measured: the other direction would transmit.
- **Sound output**: a tone left, right and on both sides, as loud as the volume is set. Then answer
  whether you heard it. After **No** you read what to check, also when the sound card's own volume is low.
- **Microphone**: speak for 4 seconds; the bar moves along. Then you hear the recording. Complete
  silence means that the mute button is on, or on a PC that Windows does not allow the microphone.

## Touch, mouse, keys, knobs

**Try** opens a screen with nine circles: tap them all, then every part of the touch screen works.
It also shows what comes in from the tuning knob, the buttons of the headset and the keyboard. These do
nothing else meanwhile, so a transmit button does not transmit. Keys are not kept in the log.

## The other lines

- **GPS**: whether a receiver is found and has a position.
- **Internet**: whether the update server answers.
- **Bluetooth**: whether the adapter works and how many devices are connected (Raspberry Pi).
- **Camera**: takes one picture, for DATV. It is not kept.
- **USB stick**: which stick is found, for example for the service log.
- **Storage**: writes 8 MB, reads it back and removes it.
- **Power supply and temperature**: a supply voltage that is too low often causes trouble with USB
  (Raspberry Pi).

The transmitter is not tested here, because that would transmit. Use [Radio tester](Radio-tester) with
a dummy load or a cable.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
