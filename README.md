# ic9700_tnc
This GNU Radio Companion (GRC) flowgraph receives audio from the IC-9700 USB audio interface and streams 48kHz audio over UDP.

The UDP stream can be fed to a software TNC for decoding packet signals from amateur satellites.

## Requirements

- GNU Radio 3.10
- IC-9700 with USB connection
- Software TNC

## IC-9700 Configuration
Set USB audio output to **IF**.

![USB AUDIO](usb_audio.png)

## Optional Waterfall Display

This flowgraph includes a waterfall display for monitoring the IC-9700 IF output signal.

The QT GUI Waterfall Sink is disabled by default, as it is not required for packet decoding. Users who wish to monitor or verify the IF output signal can enable the block within GNU Radio Companion.


## Usage

Start the GNU Radio flowgraph, and start software TNC listening for the UDP audio stream.

The following example demonstrates successful reception of CubeBel-2 telemetry using Direwolf.

```
$ direwolf -t 0 -d p -q d -T "%D %H:%M:%S %Z" -c ./direwolf.conf -r 48000

...

EU11S audio level = 81(+16/-18)    __|||____
[2.3 12/08/26 11:52:33 UTC] EU11S>EU1XX:<0x14>...
------
U frame UI: p/f=0, No layer 3 protocol implemented., length = 216
 dest    EU1XX   0 c/r=0 res=3 last=0
 source  EU11S   0 c/r=0 res=3 last=1
  000:  8a aa 62 b0 b0 40 60 8a aa 62 62 a6 40 61 03 f0  ..b..@`..bb.@a..
  010:  14 da d6 00 00 32 10 12 00 00 00 00 00 f5 10 05  .....2..........
  ...

  0c0:  43 75 62 65 42 65 6c 2d 32 20 42 65 61 63 6f 6e  CubeBel-2 Beacon
  0d0:  20 54 52 58 2d 53 65 63                           TRX-Sec
------
```

