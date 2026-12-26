# Audio and USB board, rev A

This board puts two USB soundcards and a serial port behind one USB cable, and connects them to a dual-band transceiver and a hand mic. It is a KiCad 9 project. Nobody has built or measured it yet.

![Top of the board](images/top.png)

The schematic is also available as a [PDF](audio-board-schematic.pdf). Parts are in [bom.csv](bom.csv).

## What's on it

- **USB:** a USB-C jack and a USB2514B hub. R52 and R53 tell a USB-C host to turn on its 5 V. Port 1 is the band A soundcard, port 2 is band B, port 3 is the serial port, and port 4 is disabled.
- **Soundcards:** two CM108B codecs. GPIO3 high keys PTT. On band B, COS pulls VOLDN low.
- **Lockout:** band A wins. While AllStar or the hand mic keys band A, Q6 stops the band B soundcard from keying. If band B is already transmitting, it drops off. See [PTT lockout and busy signals](#ptt-lockout-and-busy-signals).
- **Soundcard names:** U9 and U10 are 93C46 memory chips that hold each soundcard's USB name. See [Naming the soundcards](#naming-the-soundcards).
- **Hand mic:** K2 rests with the hand mic connected to the transceiver, so the mic works with USB unplugged. It moves to the soundcard only while codec A is keying and the hand mic isn't pressed.
- **COS:** band B uses the transceiver's squelch output. Band A has no COS circuit, because the mic jack carries no squelch signal. AllStar detects voice in software instead.
- **Lights:** the PTT and band B COS lights follow the signal lines, so the band B PTT light stays dark when the lockout blocks it. The band A receive light is on when codec A's GPIO1 is high, so it works only while AllStar is running.
- **Serial:** a CP2102N and a MAX3232 give RS-232 on an RJ-45.
- **RX disable:** the CP2102N's GPIO.3 can ground the receiver on the RF board from software, whatever the panel switch says. See [RX disable override](#rx-disable-override).

## Layout

The board is divided into areas, each behind its jack: USB hub and power, serial, band B, band A, and hand mic. Lines on the board mark the borders. The two soundcard areas use the same arrangement, and the light driver U8 sits between them. Each soundcard's name memory is on its left, its PTT parts are at the bottom left, and its level trimmers are along the bottom edge.

## Connections

With the board seen from above and the jacks at the top, the order from left to right is USB, serial, band B, band A, speaker A, hand mic. Facing the jacks from outside the box, it runs right to left.

| Connector | Use | Pins |
| --- | --- | --- |
| J1 | Host, USB-C, USB 2.0 speed | |
| J2 | RF board J6 | 1 +5 V, 2 GND, 3 PTT_A, 4 PTT_B, 5 not connected, 6 RX_DIS |
| J3 port A | Transceiver mic jack | 1 up, 2 8 V, 3 GND, 4 PTT, 5 mic ground, 6 mic audio, 7 speaker audio in (optional), 8 down |
| J3 port B | Transceiver data jack | 1 receive audio, 2 transmit audio, 3 PTT, 4 COS, 5 not connected, 6 to 8 GND |
| J4 | Hand mic | Same as port A, with pin 7 open |
| J6 | Transceiver speaker output, 3.5 mm | Tip audio, sleeve return, ring not connected |
| J5 | Transceiver serial port | 1 CTS in, 3 receive in, 5 GND, 6 transmit out, 8 RTS out, others open |

Port B is J3 pins 1 to 8 and port A is J3 pins 13 to 20.

Plugging into J6 disconnects port A pin 7, so band A audio comes from one or the other. For most transceivers, a plain mic cable plus a 3.5 mm mono cable is enough. The signal return is the mic cable's ground: R29 (4.7 kΩ) keeps the plug sleeve off the box ground, because some speaker outputs drive both wires. J6 has a metal bushing, so keep it from touching a metal case.

| Jumper | Fit it when |
| --- | --- |
| JP2 | Software should see band B COS. Leave it open for Dire Wolf |
| JP3 | The transceiver's data port is set to 1200 baud, which needs a much lower level |

## Naming the soundcards

A new board shows two soundcards with the same default name. [F4JNT's CM108B EEPROM Manager](https://github.com/F4JNT-AF/CM108B_EEPROM_Manager) writes a name to each one over USB. It has to be done once per box, and the name then shows on any computer. The steps below come from reading the script and the Linux source, and haven't been run on this board.

The script always opens the first CM108B it finds, and this board has two, so hide one while you write the other:

1. Find the two soundcards' USB paths, such as `1-1.1` (hub port 1, band A) and `1-1.2` (hub port 2, band B). `lsusb -t` shows the tree.
2. Hide band B: `echo 0 | sudo tee /sys/bus/usb/devices/1-1.2/authorized`
3. Set the product name to `BAND_A` in the script's `config.ini`, leave VID, PID and HID alone, and run it with `--burn_config config.ini`.
4. Write `1` to the same `authorized` file, hide band A instead, and repeat with `BAND_B`.
5. Unplug the box, plug it back in, and check with `arecord -l`.

Use the underscore. Linux drops it from the short ALSA ID, which gives `hw:BANDA` and `hw:BANDB`. With a space, it would keep only the last word, giving `hw:A` and `hw:B`.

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

## PTT lockout and busy signals

The lockout is hardware, so it works whatever the software does. It needs no software or USB data, and doesn't affect the hand mic, including when USB is unplugged. The band B software isn't told when it's blocked. Anything it sends without a retry, such as an APRS beacon, is lost.

Each soundcard's GPIO4 is an input that reads 1 while the other band transmits:

| Soundcard | GPIO4 reads 1 when |
| --- | --- |
| Band A | Band B is transmitting |
| Band B | AllStar or the hand mic is transmitting on band A |

- **Band B:** a helper program can read it from the soundcard's `/dev/hidraw` device. The CM108B sends a report whenever a GPIO input changes. GPIO4 is bit 3 (`0x08`) of the second data byte, HID_IR1.
- **Band A:** AllStar takes over this soundcard's control interface, so read the signal through AllStar. Set `gpio4 = in` in `usbradio.conf`, and app_rpt then sets the variable `RPT_URI_GPIO4`, which can trigger events in `rpt.conf`.

This comes from the CM108B datasheet and the AllStarLink source, and hasn't been tested. Leave GPIO4 as an input. R54 and R55 protect the chips if software sets it as an output by mistake.

To remove the lockout, for example with two separate transceivers, leave out Q6. The busy signals still work.

## RX disable override

Software can take the receiver off the antenna without anyone touching the RX ENABLE switch. It can only disable: with the switch off, the receiver stays grounded.

| CP2102N GPIO.3 | RX_DIS (J2 pin 6) | Receiver |
| --- | --- | --- |
| High, or not driven | Low | Follows the RX ENABLE switch |
| Low | High | Grounded |

Q7 inverts the pin, and R57 holds Q7 on while the pin floats. So the override is off when the box powers up, while the chip is in reset, and with the control cable unplugged.

The GPIO is on the serial chip, not a soundcard, because Dire Wolf rewrites every GPIO on its soundcard each time it keys. Linux shows the CP2102N's pins as a GPIO chip, where GPIO.3 is line 3. `gpiodetect` lists the chip, and `gpioset` from libgpiod can drive the line. This comes from the Linux `cp210x` driver source and hasn't been tested.

Unplugging the box or cutting its USB power always returns the override to off. A host reboot that leaves USB power on may keep the last setting, so have the software set the line at startup.

## Specific to certain transceivers

Everything else on the board is generic. These parts follow the Kenwood TM-V71, and need checking for any other model, including the TM-D700:

- J3 port A and J4 use Kenwood's 8-pin mic order, including 8 V on pin 2.
- Port A pin 7 expects speaker audio or nothing. The TM-V71 leaves it unconnected, so that model uses J6. Check what another model puts on the pin before using a straight cable.
- Q4 expects a squelch output that goes high when squelch opens.
- The serial cable's far end depends on the model. J5 itself follows the common Cisco console order.

## Ordering

Four layers, 159 × 46 mm, 1.6 mm FR-4: signals and ground on the outside, a ground plane on layer 2, and +5 V and +3.3 V on layer 3. The smallest tracks and gaps are 0.2 mm and 0.15 mm, and the smallest vias are 0.5 mm with a 0.3 mm hole.

The host USB pair is 0.25 mm wide with a 0.15 mm gap, which works out to about 92 Ω with 0.21 mm between layers 1 and 2. Pick a stackup close to that. All parts are on the top. Parts are in [bom.csv](bom.csv).

The board slides into the slots of a Hammond 1455T1201 box, which is why the outer 3.5 mm on each side is bare. The [end plates](../end-plates/README.md) have matching cutouts.

Check these before ordering:

1. **USB-C jack, J1:** the shell is set to stick out about 0.5 mm past the board edge. Check that a cable still plugs in fully through the end plate.
2. **RJ-45 jacks:** print the board at full size and check that the jacks fit and open toward the front edge.
3. **RJ-45 lights:** the schematic assumes pins 9 and 10 are the green LED, 11 and 12 the yellow one, and the first pin of each pair is the anode. Check a real RJHSE-5384 and RJHSE-5384-02.
4. **C24 and C31:** the CM108B datasheet gives no value for the VREF capacitors, so 1 µF is a guess.
5. **U9 and U10:** the wiring follows the CM108B pin descriptions, not a C-Media reference circuit. R50 and R51 keep the memory chips deselected while power comes up.

Each CP2102N also needs GPIO.0 and GPIO.1 set to TXT and RXT once with Silicon Labs' configurator. Until then the serial LEDs stay dark.

## Factory assembly

Have a board house fit the surface-mount parts. U1 and U5 have contacts underneath, and U3 and U4 have pins 0.5 mm apart, so they are hard to solder by hand. Upload the gerbers, [audio-board-assembly-bom.csv](audio-board-assembly-bom.csv) and [audio-board-assembly-positions.csv](audio-board-assembly-positions.csv).

The part numbers are for JLCPCB, and were in LCSC's stock listings in late 2026. JLCPCB may still match or stock them differently.

**Check the preview before paying.** The rotations use a published KiCad-to-JLCPCB correction table and haven't been tried. Compare pin 1 on every chip, and the stripe on every diode, with the board picture.

That leaves these through-hole parts to solder by hand: J2 to J6, JP2, JP3, RV1, RV2 and RV4.

## Checks run

KiCad 9.0.9 reports no electrical or design rule errors, no unrouted nets, and a layout that matches the schematic. The electrical check gives eight warnings about symbols that differ from the library copy. The design rule check gives 15 warnings: 14 for jack outlines that run past the board edge on purpose, and one for J6, whose board-edge notch was moved into the board outline.
