# RF board, rev A

This board lets a receiver share one antenna with a dual-band (2 m and 70 cm) transceiver, and grounds the receiver whenever the transceiver transmits. Nothing on it is specific to one radio model. In this project the receiver is an SDR. It is a KiCad 9 project. Nobody has built or measured it yet.

![Top of the board](images/top.png)

## How it works

- The antenna and transceiver connectors are joined by one track, so the transceiver is on the antenna whatever the rest of the board does.
- The receiver branch leaves that track through C1 and a quarter-wave length of RG-316 (W1, soldered from J4 to J5).
- With K1 unpowered, the far end of W1 is grounded. The branch then looks like an open circuit to the transceiver, and the receiver is disconnected.
- With K1 powered, the receiver shares the antenna. The transceiver and the receiver each lose about 3.5 dB of receive signal.
- D1 and D2 short the line within microseconds of a transmit signal, while K1 is still moving. D3 limits what reaches the receiver.

K1 is powered only when the RX ENABLE switch is closed, RX_DIS is low, and nothing has transmitted for about 80 ms. A transmission is either PTT line going low, or the detector seeing more than roughly 0.3 W on the antenna line.

**Turn RX ENABLE off when no receiver is connected.** By calculation, an open SMA with sharing on can cost the transceiver more than 10 dB of receive signal on either band. With the switch off, the branch costs about 0.1 dB.

## Connections

| Connector | Pins |
| --- | --- |
| J6, to the audio board through the divider | 1 +5 V, 2 GND, 3 PTT_A, 4 PTT_B, 5 TX_N, 6 RX_DIS |
| J7, panel switch | Close to enable the receiver |

PTT_A and PTT_B are active low. TX_N goes low during transmit.

RX_DIS is an input. A high level (3 V or more) grounds the receiver whatever the RX ENABLE switch says, and sharing resumes about 80 ms after it goes low again. R16 holds it low when nothing is connected, so the board works as before with pin 6 left open. The [audio board](../audio-board/README.md#rx-disable-override) drives it from a GPIO.

Two details of the transmit sensing:

- U2's spare gate squares up the transmit signal before it resets the 80 ms timer. A PTT line that only gets down to about 0.6 V, such as the hand mic through its series diode, still resets it fully.
- R10 and R11 are 2010 size (0.75 W). Once K1 has dropped, the diode bias current flows through the relay contact instead, about 100 mA, which puts 0.24 W in each resistor for the whole transmission.

## Ordering

Two layers, 159 × 74.8 mm, 1.6 mm FR-4, 1 oz copper. The RF tracks are 2.0 mm wide with a 0.5 mm gap to ground, which works out to about 50 Ω on that board. Parts are in [bom.csv](bom.csv).

The board slides into the slots of a Hammond 1455T1201 box behind the audio board. Two notches in the front edge make room for the backs of the SO-239s, and a shallower one for the SMA flange. The bare pads along the back edge solder to a [divider](../end-plates/README.md) that shields the audio board.

Check these with real parts on a full-size print before ordering:

1. **SO-239 notches:** they are 6 mm deep, which is an estimate. The body behind the panel must clear the notch, and the center pin must reach its pad.
2. **Relay and SO-239 ground lugs:** check that they line up with their pads and holes.

## Factory assembly

A board house can fit the small parts, using [rf-board-assembly-bom.csv](rf-board-assembly-bom.csv) and [rf-board-assembly-positions.csv](rf-board-assembly-positions.csv).

The part numbers are for JLCPCB, and were in LCSC's stock listings in late 2026. JLCPCB may still match or stock them differently.

**Check the preview before paying.** The rotations use a published KiCad-to-JLCPCB correction table and haven't been tried. Compare pin 1 on every chip, and the stripe on every diode, with the board picture.

Fit these by hand:

- J1 to J3, J6, J7, K1 and the coax W1.
- L1, because LCSC's 330 nH part resonates at 300 MHz and this board needs more than 450 MHz. Bourns CW2012A-R33J is listed at 600 MHz and 0.3 A.
- D1, D2 and R1, which stay off until the coax is trimmed. See the next section.

## First power-up

1. Leave out D1, D2 and R1. Fit W1 at 370 mm.
2. With K1 unpowered and 50 Ω on the transceiver port, sweep the antenna port. Trim W1 until SWR is lowest near 146 MHz and 440 MHz, at about 351 mm.
3. Fit D1, D2 and R1, then sweep again.
4. Transmit into a dummy load at 5 W, then 50 W. Measure the SMA port through a 40 dB attenuator. Don't connect a receiver until it stays under −10 dBm.

## Checks run

KiCad 9.0.9 reports no electrical rule errors, no design rule violations, no unrouted nets, and a layout that matches the schematic. The electrical check gives three warnings about symbols that differ from the library copy. The SMA pads run to the board edge on purpose, and `rf-board.kicad_dru` exempts them from the edge clearance rule.
