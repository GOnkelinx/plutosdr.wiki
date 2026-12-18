Digital amateur television: receive and transmit DVB-S2 and DVB-S, made for the wideband
transponder of QO-100 (uplink 2401.5-2410.0 MHz, downlink 10491-10499.5 MHz). Open it from
**MENU > DATV**; **&lt; Transceiver** goes back, the **?** at the top right opens this page. All
frequencies are sky frequencies: the transverter / LNB profile (QO-100) converts them for the
SDR.

## Receive

- **Frequency (downlink)**: the centre of the DATV signal. Tap it to type a frequency, or
  pick a **QO-100 channel** (500 kHz grid from 10492.75 to 10499.25 MHz, 14 channels). The tuning knob moves 10 kHz.
- **Symbol rate**: 33 to 1000 kS/s, or **Scan**: the receiver measures the bandwidth of
  the signal and tries the usual rates (333, 500, 1000, 250, 125, 66, 33 kS/s).
- **Standard**: Automatic tries DVB-S2 and DVB-S at the same time; choose one to save CPU.
- The status line shows **LOCK** with the received mode (e.g. DVB-S2 QPSK 2/3), the
  **MER** (signal quality in dB), the carrier offset, the transport stream rate and the
  number of damaged packets. Below it: the service and provider name (the callsign of the
  station), video and sound format.
- **Hardware decoder**: on the Raspberry Pi H.264 is decoded by the GPU (h264_v4l2m2m);
  H.265 is decoded in software (small pictures only).
- **Record TS**: writes the received transport stream to a file datv-&lt;date>-&lt;time>.ts in
  the settings folder (play it with VLC).
- **UDP output**: sends the transport stream to address:port (default 127.0.0.1:1234), for
  VLC or ffplay ("udp://@:1234").

The 1.5 MS/s QO-100 beacon is too wide for the receiver (2.048 MS/s sample rate): the
highest symbol rate is 1000 kS/s. 16APSK and 32APSK are not supported.

### On the screen: DATV receive

![On the screen: DATV receive](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv.png)

| No. | What | What it does |
|---|---|---|
| **1** | &lt; Transceiver | Back to the radio. |
| **2** | DATV receive | This screen. |
| **3** | DATV transmit | Send a test card, a video or a camera. |
| **4** | Picture | The received picture. Below it the state of the reception. |
| **5** | Frequency | Tap to type it. |
| **6** | QO-100 channel | Or pick a channel. |
| **7** | Symbol rate | Scan finds it by itself. |
| **8** | Standard | DVB-S2, DVB-S or automatic. |
| **9** | Hardware decoder | Let the graphics chip of the Raspberry Pi do the work. |
| **10** | Record TS | Saves what you receive to a file. |
| **11** | UDP output | Sends the stream to VLC at this address. |

## Transmit

- **Frequency (uplink)** or a **QO-100 channel**: the uplink frequency (downlink minus
  8089.5 MHz). With the QO-100 profile active the signal must lie completely inside
  2401.5-2410.0 MHz.
- **Symbol rate**, **Modulation** (DVB-S2 QPSK / 8PSK, DVB-S QPSK), **FEC**, **Frame**
  (normal or short), **Roll-off** and **Pilots**. The status line shows the transport
  stream rate of the chosen mode and the video bit rate (automatic: about 75 % of the
  transport stream minus the sound).
- **Source**: the built-in **Test card** (colour bars, your callsign and locator, clock),
  a **Video file** (any format FFmpeg reads; it loops) or a camera. Cameras are listed
  automatically: the Raspberry Pi camera (ribbon cable, through rpicam-vid) and USB
  cameras (V4L2, MJPEG or YUYV). The refresh button searches again after plugging one in.
  When the camera disappears the test card is sent with NO CAMERA until it is back.
- **Rotate camera picture** (only with a camera): not rotated, 90° clockwise, 180° (camera upside
  down) or 90° anticlockwise. It works at once, also while transmitting. Turned a quarter the
  picture gets black bars at the sides, so nothing is stretched or cut off.
- **Picture size** and **Frame rate**: changing the symbol rate proposes a size (320x240
  at 15 fps up to 125 kS/s, 640x480 at 25 fps up to 500 kS/s, 1280x720 for 1000 kS/s).
- **Video codec** H.264 or H.265, **Sound (microphone)** as MPEG audio layer II, 64 kbit/s.
  H.265 is made by the processor: a Raspberry Pi 4 uses its fastest setting, with a little less picture
  quality than a Raspberry Pi 5. H.264 is made by the video chip of the Raspberry Pi 4.
- The preview shows the picture that is sent. The service name in the stream is your
  callsign (settings, station).

Transmitting follows the same safety rules as the transceiver: transmit must be enabled
in the settings, nothing is sent until you press TX, and the transmit timeout
stops it. The **Power** you set is remembered for this screen. Raise the power slowly while you watch your own signal on the downlink.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
