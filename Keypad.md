The keypad opens wherever a number is typed: a frequency (long press on the frequency, the
transmit box, the decoder frequency, a memory channel), a channel number, an instrument value or
a value in the settings. It lies over the screen; the radio keeps running underneath.

## On the screen: The keypad

![On the screen: The keypad](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_keypad.png)

| No. | What | What it does |
|---|---|---|
| **1** | Value | What you have typed. Grey = the present value. |
| **2** | Digits | Type the number, with a point for the decimals. |
| **3** | GHz, MHz, kHz, Hz | The unit. It also finishes: 145.6 and then MHz. |
| **4** | Backspace | Removes the last digit. |
| **5** | Esc | Closes without changing anything. |
| **6** | ? | Help. |

## Typing a value

- The title says what you are typing; **?** opens this page. The grey number in the display is
  the current value; it disappears as soon as you type.
- The keys: **7 8 9**, **4 5 6**, **1 2 3** and **0 . -** in four rows, a unit key at the end of
  each row, and at the bottom the backspace key and **Esc**.
- **0-9** and **.** type the number (one decimal point, at most 14 characters).
- **-** switches the sign (the minus sign goes in front).
- The backspace key removes the last character.
- A **unit key** at the right ends the entry: the value is the typed number times that unit
  (14.2 + **MHz** = 14 200 000 Hz). Which units there are depends on the value: **GHz**, **MHz**,
  **kHz**, **Hz** for a frequency; **dB** or **dBm** for a level; **s** and **ms** for a time;
  **OK** for a plain number (a channel number, a code); in the function generator also **mHz**,
  **us**, **V**, **mV**, **%** and **deg**. Empty places (no unit) do nothing.
- A unit key with nothing typed (or only "-" or ".") closes the keypad without a change.
- **Esc** or a tap beside the keypad cancels: nothing changes.
- A value the screen cannot use (outside the range of the radio, for example) is refused there
  with a message, or set to the nearest allowed value.

## Physical keyboard

A USB keyboard (or the PC keyboard) works too while the keypad is open:

- digits (on AZERTY also without Shift), **.** or **,** (both give the decimal point) and **-**;
- **Backspace** or **Delete** removes the last character;
- **Enter** ends the entry in **MHz** when that unit is offered, otherwise in the first unit;
- the first letter of a unit picks the first unit with that letter: **g** = GHz, **m** = MHz,
  **k** = kHz, **h** = Hz, **d** = dB or dBm, **s** = s, **o** = OK (in the function generator
  **m** = mHz or mV, **u** = us, **v** = V);
- other keys do nothing;
- **Esc** cancels.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
