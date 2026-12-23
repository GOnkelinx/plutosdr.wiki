The Bluetooth adapter of the Raspberry Pi, mainly for a wireless headset: receive audio and
microphone for transmitting. On a PC this tab shows "Not available on this computer".

## On the screen: Tab Bluetooth (grey on a PC; it works on the Raspberry Pi)

![On the screen: Tab Bluetooth (grey on a PC; it works on the Raspberry Pi)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_bluetooth.png)

| No. | What | What it does |
|---|---|---|
| **1** | Bluetooth on | Switches the adapter on. |
| **2** | Visible | Other devices can find the radio. |
| **3** | Scan | Looks for headsets. First put the headset in pairing mode. |

## Adapter and devices

- **Adapter**: name and address of the adapter, "scanning..." while it searches.
- **Bluetooth on**: switches the adapter on or off.
- **Visible to other devices**: the Pi can be found and paired from the other device.
- **Scan** / **Stop scan**: put the headset in pairing mode first, then scan. A scan costs
  radio time (and Wi-Fi, on the same chip): stop it when the device is found.
- **Progress bar** (below Scan): moves while a scan runs, or while pairing, connecting,
  disconnecting or forgetting a device, with what it does and for how many seconds.
- Each device shows its name, address, signal strength, battery and whether it is paired or
  connected, with buttons:
  - **Pair** (**Cancel** while pairing), then **Connect** / **Disconnect**;
  - **Trust** / **Untrust**: a trusted device may connect by itself;
  - **Forget**: removes the pairing.
- The line under the list shows the result of the last action: "...: done." or "...: failed:" with the
  reason. When connecting is refused: is the device switched on, and not in use by two other devices
  (phone, PC)? Disconnect it there. Still refused: **Forget** it here, put it in pairing mode and pair
  it again.

## Pairing questions

While pairing, the device can ask a question that appears on the screen:
- a code to compare: **Yes** when the device shows the same code, otherwise **No**;
- a PIN code (often 0000 or 1234) or a passkey (up to 6 digits) to type, then **OK**;
- a code to type on the device itself: **OK** after typing it there;
- a request for access: **Yes** or **No**.
If the device withdraws the question, the window closes by itself.

## Audio

A connected headset appears twice in the audio output menu (speaker button) and in the
microphone list (tab Transmit):
- **(music, A2DP)**: good stereo sound, but no microphone;
- **(headset + mic, HFP)**: telephone quality (8 or 16 kHz mono) with microphone. Use this one
  for both receive audio and transmitting.

When the headset disconnects, the program falls back to another sound card. This needs the
bluez-alsa packages on the Pi (tools/install-bluetooth.sh).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
