Settings (gear wheel) - tab **Tasks**: a task manager, like the one of Windows. It shows how busy the
computer is and which part of the program uses the processor. It only looks: nothing can be stopped here.
It measures once a second, while the tab or the small window (below) is shown.

## Processor and memory

- **Processor**: how busy the whole processor is, in %, and below it a bar per core. The Raspberry Pi 4
  has 4 cores.
- **Memory**: the share of memory in use; below it the memory in use and the total. **This program** is the memory of Pluto Radio itself. **Swap**
  appears when the system has swap space.
- **Running for**: how long the computer has been on. **Temperature**: of the processor (Raspberry Pi;
  above about 80 °C it slows down).
- **GPU**: how busy the graphics processor is. Raspberry Pi: the 3D unit (V3D); the video decoder
  and the camera are not counted (the system does not report them). Windows: the busiest kind of
  engine (3D, video ...), as in its task manager. "not measurable" = the system does not tell.
- **Disks**: how fast all disks together are read (blue) and written (orange); SD card, USB sticks.
- **Network**: received (blue) and sent (orange) in bit/s, all connections together, and below it
  each connection on its own (eth0, wlan0 (Wi-Fi), eth1 = the Pluto's USB network ...).
- Every tile has a graph of the last minute. The graphs of disks and network scale themselves: the
  value in the corner is the top of the graph.

## Small window

The switch **Small window** puts a small window on top of every screen (radio, decoders, DATV,
instruments, dialogs) that keeps measuring after the settings close: the processor with its highest
value of the last minute, the two busiest threads of the program, memory, GPU and network, with a
small graph (blue = processor, green = GPU). Drag it where you want it; the cross closes it. Use it
to see what a mode needs: start DATV, a decoder or an instrument and watch the values and which thread
is busiest. It is not kept after a restart.

## The list

- **This program**: every thread of Pluto Radio with what it does, its share of the
  processor (**CPU %**), the processor time it used since the start (**CPU time**) and its number (**ID**).
  **main** is the user interface. A thread without a name (**-**) belongs to a library: sound, the radio's
  driver and so on.
- **All processes**: every program running on the computer, with its share of the processor, its memory,
  its number of threads and its process number (**PID**). The 60 at the top of the sort order are shown.

CPU % is the share of the whole processor, all cores together: on a Raspberry Pi 4 one thread that keeps
one core busy shows 25 %. Tap a heading to sort by that column; the arrow shows which one is used.

When the sound stutters or the waterfall is slow, look here for what takes the processor: usually a
decoder or an instrument. Close it, or choose a smaller span.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
