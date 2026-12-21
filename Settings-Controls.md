External controllers: the Icom RC-28 tuning knob (USB) and, on the Raspberry Pi, the buttons
of a USB headset (volume +, volume -, mute). Every kind is listed, plugged in or not; the
title shows **connected** or **not connected**. Controllers are also found when they are
plugged in later.

## On the screen: Tab Controls

![On the screen: Tab Controls](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_controls.png)

| No. | What | What it does |
|---|---|---|
| **1** | Controllers | One list per controller in use, one of each kind; None removes it. Choosing a kind adds an empty list below. |
| **2** | Gear | Opens the setup window of that controller: port, knob speed and acceleration, what every button does. |

## Which controllers

- **Controller 1, 2, ...**: the controllers in use, one of each kind. Choose a kind in the last list
  (**None** at first) and a new empty list appears below it, until every kind is chosen. **None** in a
  list removes that controller: it is ignored from then on. Each list shows whether the controller is
  connected.
- The gear next to a list opens that controller's setup window (port, knob, what every button does,
  learning); **Close** shuts it. A newly chosen controller opens it at once.

## Per controller

- **Tuning knob: speed**: x0.25 (very slow) to x4 (very fast), default x1 = one tuning step
  per click. Slower than x1, several clicks make one step.
- **Tuning knob: acceleration (faster turning = bigger steps)**: on by default.
- **Button ...**: what each button does: Nothing, Transmit (hold), Transmit on/off, Next /
  Previous step size, Next / Previous mode, One step up / down, Repeater reverse, Sound
  on/off, Volume + / -, CW paddle dit / dah (for the keyer, held). Keep a button for the volume
  or One step up / down pressed and it goes on by itself.

Defaults: RC-28 **TRANSMIT** = Transmit (hold), **F-1** = Next step size, **F-2** = Next mode;
headset **Volume +** / **Volume -** = volume, **Mute** = Sound on/off. The LED of the RC-28
lights while transmitting.

## Keyboard and mouse

On the Raspberry Pi you can plug them in (USB) at any time; they work within about a second.

- **Keyboard**: the arrow keys go from key to key on every screen and in every menu, **Enter**
  presses the key with the frame, **Esc** closes a menu. **Tab** / **Shift+Tab** go to the next /
  previous control, also out of a slider, list or text field, where the arrows change the value. Tap or click a text field first, then type. The layout (AZERTY,
  QWERTY ...) is the one of the Raspberry Pi: set in Raspberry Pi Imager, or with
  **sudo raspi-config** > Localisation Options > Keyboard, then restart the program.
- **Mouse**: the left button is a tap. The wheel scrolls the list under the pointer; where
  there is nothing to scroll it tunes, one step per click. Scroll bars can be dragged.

## Network control (rigctld)

Programs such as WSJT-X, fldigi, Gpredict or a logbook can tune this radio over the network, as
if it were a radio behind Hamlib's **rigctld** (choose the rig model "Hamlib NET rigctl", model 2).

- **rigctld port**: on/off (off by default). **TCP port**: default 4532.
- **Also from other computers on the network**: off = only programs on this computer.
- **Allow PTT (transmit) over the network**: off by default. Even then all transmit rules apply
  (transmit allowed, timeout, band limits); the transmitter is released when the program
  disconnects.

Understood: frequency, mode (USB, LSB, CW, AM, FM, WFM, PKTUSB ...), VFO, PTT, split frequency
and the usual queries of WSJT-X and fldigi.

## Fan

At the end of the tab, on the Raspberry Pi: a fan switched by a GPIO pin through a transistor, so it
stops at **Switch off**. Wiring diagram and settings: [Fan on a GPIO pin](Settings-Fan-on-a-GPIO-pin).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
