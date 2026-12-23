External controllers: tuning knobs, jog wheels, MIDI controllers, the buttons of a USB headset, a
homemade knob, a CW key on a serial adapter. Choose the ones you use, then set up each one: what the
knob does and what every button does. Controllers are also found when they are plugged in later.
Below them on the same tab: [network control (rigctld)](Settings-Controls#network-control-rigctld) and, on the
Raspberry Pi, the [fan](Settings-Controls#fan).

## On the screen: Tab Controls

![On the screen: Tab Controls](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_controls.png)

| No. | What | What it does |
|---|---|---|
| **1** | Controllers | One list per controller in use, one of each kind; None removes it. Choosing a kind adds an empty list below. |
| **2** | Gear | Opens the setup window of that controller: port, knob speed and acceleration, what every button does. |

## Which controllers

- **Controller 1, 2, ...**: the controllers in use, one of each kind. Choose a kind in the last list
  (**None** at first) and a new empty list appears below it, until every kind is chosen. **None** in a
  list removes that controller: it is ignored from then on. Each kind in a list shows **connected**
  when it is plugged in now.
- The gear next to a list opens that controller's setup window (port, knob, what every button does,
  learning); **Close** shuts it and applies the settings. A newly chosen controller opens it at once.

## Kinds of controller

- **Icom RC-28**: tuning knob with the buttons **TRANSMIT**, **F-1** and **F-2** (USB). Its LED lights
  while transmitting. On Windows it is untested.
- **Headset buttons** (Raspberry Pi): **Volume +**, **Volume -** and **Mute** of a USB headset. On a PC
  Windows uses these keys itself, so they are not offered there.
- **Griffin PowerMate**: knob, its press is the button **Press**.
- **Contour ShuttleXpress** (buttons 1-5) and **Contour ShuttlePRO v2** (buttons 1-15): jog wheel =
  tuning knob, plus the shuttle ring (see **Shuttle ring** below).
- **Elecraft KPOD**: knob, buttons 1-8, **Rocker left** and **Rocker right**.
- **FlexRadio FlexControl** (USB serial): knob, **Aux 1**, **Aux 2**, **Aux 3** and **Knob** (pressing
  the knob), each also as a long press (**Aux 1 long** ...).
- **MIDI controller**: any MIDI device with a knob (endless encoder or fader) and buttons, up to 8
  buttons. Learned: see [Learning](Settings-Controls#learning).
- **Homemade on USB serial (Arduino, ESP32, Teensy)**: your own knob and up to 8 buttons on a
  microcontroller (see [Homemade](Settings-Controls#homemade-on-usb-serial)).
- **CW key or paddle on a USB-serial adapter**: a straight key or paddle on the control lines **CTS**,
  **DSR**, **DCD** and **RI** of a USB-serial adapter: the key connects such a line to RTS or DTR,
which the program switches on.
- **Other input device (BLE knob, Arduino as keyboard ...)** (Raspberry Pi): any device that the
  system sees as a keyboard, mouse or knob, for example a Bluetooth knob or an Arduino that acts as a
  USB keyboard. Learned, up to 8 buttons.
- **Rotary encoder on the Pi's GPIO pins** (Raspberry Pi): a bare rotary encoder with push button on
  the header (see [GPIO knob](Settings-Controls#gpio-knob)).

Defaults: RC-28 **TRANSMIT** = Transmit (hold), **F-1** = Next step size, **F-2** = Next mode;
headset **Volume +** / **Volume -** = volume, **Mute** = Sound on/off; PowerMate **Press** = Next step
size; ShuttleXpress / ShuttlePRO buttons 1-5 = Previous mode, Previous step size, Transmit on/off, Next
step size, Next mode; KPOD buttons 1-4 = Next step size, Previous step size, Next mode, Previous mode;
FlexControl **Aux 1** / **Aux 1 long** = Next / Previous step size, **Aux 2** / **Aux 2 long** = Next /
Previous mode, **Aux 3** = Sound on/off, **Knob** = Next step size, **Knob long** = Repeater reverse;
CW key **CTS** = CW paddle dit, **DSR** = CW paddle dah; GPIO knob **Push button** = Next step size.
All other buttons do nothing until you choose an action.

## Setup window

At the top: **connected** or **not connected**, refreshed every second. Then, depending on the kind:

- **Serial port** (FlexControl, homemade, CW key) or **Device** (MIDI controller, other input
  device): where the controller is. **(none)** = not used; a stored port that is not there now shows
  **(not found)**. The round arrow reads the list again (after plugging in). One serial port serves one
  controller: a port in use by another kind is refused with "... is already used by: ...".
- **Speed (baud)** (homemade): 1200 to 115200 Bd, default 115200; the same as in your sketch.
- **Knob sends** (MIDI): how the knob's control change counts: **Relative: 1..63 up, 127..65 down**
  (default, most endless encoders), **Relative: 64 = still** (64 + steps), **Relative: bit 6 = down**,
  or **Absolute 0..127 (a fader)** (the change of position tunes). If the knob tunes the wrong way or
  jumps, try another one.
- **Shuttle ring** (Contour): **Tunes, faster the further it turns** (default; from 2 up to 160 steps a
  second while it is held turned) or **Off**.
- **Keep its keys from typing elsewhere** (other input device): on (default) = its keys only reach this
  setup, they do not also type in a text field or work as arrow keys.
- **Pin A (GPIO)**, **Pin B (GPIO)**, **Push button (GPIO)** and **Boot configuration (active after a
  restart)** (GPIO knob): see [GPIO knob](Settings-Controls#gpio-knob).
- **Tuning knob: speed**: **x0.25 (very slow)**, **x0.5 (slow)**, **x1 (normal)** (default = one tuning
  step per click), **x2 (fast)** or **x4 (very fast)**. Slower than x1, several clicks make one step.
- **Tuning knob: acceleration (faster turning = bigger steps)**: on by default. Off = every click is one
  step, however fast you turn.
- **Tuning knob: control (tap, then turn it)** (learned kinds): which knob of the device tunes.
- **Button ...**: what each button does: **Nothing**, **Transmit (hold)**, **Transmit on/off**, **Next
  step size**, **Previous step size**, **Next mode**, **Previous mode**, **One step up**, **One step
  down**, **Repeater reverse**, **Sound on/off**, **Volume +**, **Volume -**, **CW paddle dit**, **CW
  paddle dah** (for the keyer, held) or **CW straight key** (keys the CW transmitter while held). Keep a
  button for the volume or One step up / down pressed and it goes on by itself.

Transmitting from a controller follows the same rules as the PTT on the screen: it must be allowed in
the tab Transmit and the timeout applies.

### On the screen: Setting up a controller (gear of a controller)

![On the screen: Setting up a controller (gear of a controller)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_ctl_setup.png)

| No. | What | What it does |
|---|---|---|
| **1** | State | Connected or not connected. |
| **2** | Knob | Speed and acceleration of the tuning knob. |
| **3** | Buttons | What each button does; the list of actions is the same for every controller. |

## Learning

The MIDI controller and the other input device have no fixed layout: you show the program which knob
and which buttons to use.

- Every **Button ...** line has a second key **Learn**. Tap it (it says **Press it now...**), then press
  the button on the device. The key then shows the code it learned.
- **Tuning knob: control (tap, then turn it)**: tap **Learn** (**Turn it now...**), then turn the knob.
- A second tap on the same key stops learning. A long press on a learned key forgets it.
- One code belongs to one line: a code learned for another line is taken away from it there.

## GPIO knob

Raspberry Pi only. A rotary encoder (for example a KY-040) on the 40-pin header: A and B to two GPIO
pins, the common pin to GND, the push button between a third pin and GND (that pin gets the internal
pull-up resistor). Modules such as the KY-040 have their own pull-up resistors for A and B; for a bare
encoder add them (10 kΩ to 3.3 V).

- **Pin A (GPIO)** and **Pin B (GPIO)**: GPIO 4 to 27 (BCM numbers), default 17 and 27. Tunes the wrong
  way: swap them.
- **Push button (GPIO)**: default 22, or **(none)**.
- **Set up** writes the encoder into the boot configuration (`/boot/firmware/config.txt`, its own
  marked block; the first change keeps a copy `config.txt.bak-pluto-knob`). It works after a **restart of
  the computer** (MENU > power). **Remove** takes the block out again. Every pin only once; a pin of the
  [fan](Settings-Fan-on-a-GPIO-pin) is refused.
- The line below says **Written. It works after a restart of the computer** or what failed. "Helper not
  installed" means that the program was not installed as a package and the root helper is missing
  (`sudo bash tools/install-autostart.sh`).

## Homemade on USB serial

A microcontroller (Arduino, ESP32, Teensy ...) on USB sends one text line per event, ending in a new line:

- `K+3` / `K-1`: the knob turned 3 steps clockwise / 1 step anticlockwise;
- `B2 1` / `B2 0`: button 2 pressed / released (buttons 1 to 8).

Choose its port and the same **Speed (baud)** as in the sketch.

## Keyboard and mouse

On the Raspberry Pi you can plug them in (USB) at any time; they work within about a second.

- **Keyboard**: the arrow keys go from key to key on every screen and in every menu, **Enter**
  presses the key with the frame, **Esc** closes a menu. **Tab** / **Shift+Tab** go to the next /
  previous control, also out of a slider, list or text field, where the arrows change the value. Tap or
  click a text field first, then type. The layout (AZERTY, QWERTY ...) is set in the tab
  [Keyboard](Settings-Keyboard).
- **Mouse**: the left button is a tap. The wheel scrolls the list under the pointer; where
  there is nothing to scroll it tunes, one step per click. Scroll bars can be dragged.

## Network control (rigctld)

Programs such as WSJT-X, fldigi, Gpredict or a logbook can tune this radio over the network, as
if it were a radio behind Hamlib's **rigctld** (choose the rig model "Hamlib NET rigctl", model 2).

- **rigctld port**: on/off (off by default). **TCP port**: default 4532.
- **Also from other computers on the network**: off = only programs on this computer.
- **Allow PTT (transmit) over the network**: off by default. Even then all transmit rules apply
  (transmit allowed, timeout, band limits); the transmitter is released when the program
  disconnects, and when you switch this off during a transmission.
- The line below shows **Off**, **Listening on port ..., ... program(s) connected**, or **Not started:**
  with the reason (for example a port that is already in use).

Understood: frequency, mode (USB, LSB, CW, AM, FM, WFM, PKTUSB ...), VFO, PTT, split frequency
and the usual queries of WSJT-X and fldigi. It only works on the radio screen and the decoder view (not
while a measuring instrument, DAB+ radio or DATV is open); PTT is refused with a LoRa decoder and with a radio that cannot
transmit.

### On the screen: Tab Controls, further down: network control

![On the screen: Tab Controls, further down: network control](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_controls_low.png)

| No. | What | What it does |
|---|---|---|
| **1** | rigctld | A Hamlib rigctld port for WSJT-X, fldigi, Gpredict: port, from other computers, PTT over the network. |

## Fan

At the end of the tab, on the Raspberry Pi: a fan switched by a GPIO pin through a transistor, so it
stops at **Switch off**. Wiring diagram and settings: [Fan on a GPIO pin](Settings-Fan-on-a-GPIO-pin).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
