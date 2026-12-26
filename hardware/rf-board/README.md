# RF board, rev A

This board lets an SDR share one antenna with a dual-band Kenwood, and grounds the SDR whenever the radio transmits. It is a KiCad 9 project. Nobody has built or measured it yet.

![Top of the board](images/top.png)

## How it works

- The antenna and Kenwood connectors are joined by one track, so the radio is on the antenna whatever the rest of the board does.
- The SDR branch leaves that track through C1 and a quarter-wave length of RG-316 (W1, soldered from J4 to J5).
- With K1 unpowered, the far end of W1 is grounded. The branch then looks like an open circuit to the radio, and the SDR is disconnected.
- With K1 powered, the SDR shares the antenna. Each receiver loses about 3.5 dB.
- D1 and D2 short the line within microseconds of a transmit signal, while K1 is still moving. D3 limits what reaches the SDR.

K1 is powered only when the SDR ENABLE switch is closed and nothing has transmitted for about 80 ms. A transmission is either PTT line going low, or the detector seeing more than roughly 0.3 W on the antenna line.

**Turn SDR ENABLE off when no SDR is connected.** By calculation, an open SMA with sharing on can cost the Kenwood more than 10 dB of receive signal on either band. With the switch off, the branch costs about 0.1 dB.

## Connections

| Connector | Pins |
| --- | --- |
| J6, to the audio board | 1 +5 V, 2 GND, 3 PTT_A, 4 PTT_B, 5 TX_N, 6 SHARE |
| J7, panel switch | Close to enable the SDR |

PTT_A and PTT_B are active low. TX_N goes low during transmit. SHARE goes high while the SDR is on the antenna.

## Ordering

Two layers, 100 × 64 mm, 1.6 mm FR-4, 1 oz copper. The RF tracks are 2.0 mm wide with a 0.5 mm gap to ground, which works out to about 50 Ω on that board. Parts are in [bom.csv](bom.csv).

Print the board at full size and check that the relay and the SO-239 lugs fit before ordering.

## First power-up

1. Leave out D1, D2 and R1. Fit W1 at 370 mm.
2. With K1 unpowered and 50 Ω on the Kenwood port, sweep the antenna port. Trim W1 until SWR is lowest near 146 MHz and 440 MHz, at about 351 mm.
3. Fit D1, D2 and R1, then sweep again.
4. Transmit into a dummy load at 5 W, then 50 W. Measure the SMA port through a 40 dB attenuator. Don't connect an SDR until it stays under −10 dBm.

## Checks run

KiCad 9.0.9 reports no electrical rule errors, no design rule violations, no unrouted nets, and a layout that matches the schematic. The electrical check gives three warnings about symbols that differ from the library copy. The SMA pads run to the board edge on purpose, and `rf-board.kicad_dru` exempts them from the edge clearance rule.
