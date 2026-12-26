# Audio and USB board, rev A

This board puts two USB soundcards and a serial port behind one USB cable, and connects them to a dual-band transceiver and a hand mic. It is a KiCad 9 project. Only the schematic exists so far: there is no board layout, and nobody has built or measured it.

The schematic is also available as a [PDF](audio-board-schematic.pdf). Parts are in [bom.csv](bom.csv).

## What's on it

- **USB:** a USB2514B hub. Port 1 is the band A soundcard, port 2 is band B, port 3 is the serial port, and port 4 is disabled.
- **Soundcards:** two CM108B codecs. GPIO3 high keys PTT. On band B, COS pulls VOLDN low.
- **Hand mic:** K2 rests with the hand mic connected to the transceiver, so the mic works with USB unplugged. It moves to the soundcard only while codec A is keying and the hand mic isn't pressed.
- **COS:** band B uses the transceiver's squelch output. Band A has no COS circuit, because the mic jack carries no squelch signal. AllStar detects voice in software instead.
- **Lights:** the PTT and band B COS lights follow the signal lines. The band A receive light is on when codec A's GPIO1 is high, so it works only while AllStar is running.
- **Serial:** a CP2102N and a MAX3232 give RS-232 on an RJ-45.

## Connections

| Connector | Use | Pins |
| --- | --- | --- |
| J1 | Host, USB 3 Type-B wired for USB 2.0 | |
| J2 | RF board J6 | 1 +5 V, 2 GND, 3 PTT_A, 4 PTT_B, 5 and 6 not connected |
| J3 port A | Transceiver mic jack | 1 up, 2 8 V, 3 GND, 4 PTT, 5 mic ground, 6 mic audio, 7 speaker audio in (optional), 8 down |
| J3 port B | Transceiver data jack | 1 receive audio, 2 transmit audio, 3 PTT, 4 COS, 5 not connected, 6 to 8 GND |
| J4 | Hand mic | Same as port A, with pin 7 open |
| J6 | Transceiver speaker output, 3.5 mm | Tip audio, sleeve return, ring not connected |
| J5 | Transceiver serial port | 1 CTS in, 3 receive in, 5 GND, 6 transmit out, 8 RTS out, others open |

Plugging into J6 disconnects port A pin 7, so band A audio comes from one or the other. For most transceivers, a plain mic cable plus a 3.5 mm mono cable is enough. The signal return is the mic cable's ground: R29 (4.7 kΩ) keeps the plug sleeve off the box ground, because some speaker outputs drive both wires. J6 has a metal bushing, so keep it from touching a metal case.

| Jumper | Fit it when |
| --- | --- |
| JP2 | Software should see band B COS. Leave it open for Dire Wolf |
| JP3 | The transceiver's data port is set to 1200 baud, which needs a much lower level |

## AllStar settings for band A

Voice detection needs the `usbradio` driver; `simpleusb` doesn't have it. These settings come from the AllStarLink source and sample files, and nobody has tested them on this board.

In `usbradio.conf`:

```ini
carrierfrom = vox     ; detect received audio
voxhangtime = 500     ; hold time in ms
ctcssfrom = no
rxdemod = speaker
gpio1 = out0          ; receive light
```

`rxsqvox` in the same file sets the threshold.

In the events section of `rpt.conf`, to drive the receive light:

```ini
cop,62,GPIO1:1 = c|t|RPT_RXKEYED
cop,62,GPIO1:0 = c|f|RPT_RXKEYED
```

## Specific to certain transceivers

Everything else on the board is generic. These parts follow the Kenwood TM-V71, and need checking for any other model, including the TM-D700:

- J3 port A and J4 use Kenwood's 8-pin mic order, including 8 V on pin 2.
- Port A pin 7 expects speaker audio or nothing. The TM-V71 leaves it unconnected, so that model uses J6. Check what another model puts on the pin before using a straight cable.
- Q4 expects a squelch output that goes high when squelch opens.
- The serial cable's far end depends on the model. J5 itself follows the common Cisco console order.

## To settle before layout

1. Check the LEDs on a real RJHSE-5384 and RJHSE-5384-02. The schematic assumes pins 9 and 10 are the green LED, 11 and 12 the yellow one, and the first pin of each pair is the anode. I could not confirm this from the drawing.
2. Draw the footprint for the USB jack, Würth 692221030100. KiCad has none, so J1 has no footprint yet.
3. Confirm the CM108B VREF capacitors, C24 and C31. The datasheet gives no value, so 1 µF is a guess.

Each CP2102N also needs GPIO.0 and GPIO.1 set to TXT and RXT once with Silicon Labs' configurator. Until then the serial LEDs stay dark.

## Checks run

KiCad 9.0.9 reports no electrical rule errors. It gives seven warnings about symbols that differ from the library copy.
