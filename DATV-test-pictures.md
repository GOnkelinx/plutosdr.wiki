Opened from the key under **Source** (transmit view, side panel) when the source is **Test
pictures**; the key shows the name of the picture in use. On the left the pictures in three
groups, each tile with its texts on it; on the right the chosen one.

- Tap a picture: it is chosen (blue frame) and shown larger on the right, with its name, a line
  about what it is for and its texts.
- Tap that larger picture, or the pen at the top right of a tile, to open the
  [test picture editor](DATV-test-picture-editor) for that picture.
- **Use this picture**: this picture is sent from now on, and the screen closes.
- **Back** goes back without another picture; texts saved in the editor and the switch **Texts on
  the camera** are kept.

## On the screen: Test pictures (Transmit > Source > Test pictures)

![On the screen: Test pictures (Transmit > Source > Test pictures)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv_pictures.png)

| No. | What | What it does |
|---|---|---|
| **1** | Back | Back to the transmit view. |
| **2** | Pictures | Built in, the camera and your own pictures. Tap = choose; the pen = texts on that picture. |
| **3** | Chosen picture | What it is for and a preview. |
| **4** | Use this picture | Sends this picture. |

## Built in

- **Colour bars 75 %**: bars and a grey scale, with your callsign, locator and the clock: checks
  colours and levels; the moving marker shows a frozen picture at the receiver.
- **Circle test card**: the classic test card of television (grid, colour bars, fine lines, grey
  steps in a circle), callsign and clock in its black boxes.
- **Grey scale**: 8 steps and a ramp: checks the black level and the gamma.
- **Grid + circle**: shows the geometry and the aspect ratio.
- **Callsign card**: your callsign and locator (Settings > Station) in large letters.
- **Black + clock**: little to encode, the best for 33-125 kS.
- **Sharpness bursts**: lines from wide to one pixel: shows where the encoder blurs at your bit
  rate.

## Camera

**Camera (live picture, texts on top)**: the same kind of texts over the live camera picture. The
tile shows a recent camera picture (grey when the camera has not run yet). There is no **Use this
picture** here (the source in the transmit panel decides); instead the switch **Texts on the
camera** puts the texts on or off. The pen opens the editor over that camera picture; **Save** in
the editor stores the texts and switches them on. They are only sent while the source is a
camera; in the transmit panel the key under **Source** then reads **Texts on the camera: on** /
**off** and opens this screen with the editor of the camera already open.

## Own pictures

**Own pictures (PNG / JPEG)**: PNG, JPEG and BMP files. **+ Import...** copies a picture into the
program (folder datv_pictures in the settings folder; the original stays where it was) and
chooses it. At most 20 MB; the picture is scaled to the transmit size when it is sent.

- On the Raspberry Pi it looks on the USB stick ("Looking on the USB stick...") and lists the
  pictures there: tap one to copy it ("Copying the picture..."), **Cancel** closes the list.
  Messages: "No USB stick found", "No pictures (PNG / JPEG) on the USB stick", "Cannot read from
  the USB stick", "This file is not a picture that can be read".
- On a PC the file dialog **Import a picture** opens ("The file is too big (20 MB at most)",
  "Cannot copy the picture").
- For a chosen own picture: **Whole picture (black bars)** or **Fill the frame (edges cut off)**
  when its shape differs from the transmit size.
- **Delete** removes the copy and its texts at once (no question). When it was the chosen picture,
  the colour bars are chosen instead.

## Texts on the picture

Callsign, locator, clock and a free text: placed per picture in the
[test picture editor](DATV-test-picture-editor); every picture keeps its own. Callsign and locator come
from Settings > Station.

- [Back to DATV](DATV)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
