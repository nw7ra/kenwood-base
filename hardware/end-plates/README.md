# End plates and divider, rev A

Two circuit boards replace the end plates of a Hammond 1455T1201 box, and a third one separates the RF board from the audio board. The board factory cuts every hole, so the box needs no drilling or milling. Nobody has built or fitted them yet.

![Front plate](images/front.png)

![Rear plate](images/rear.png)

![Divider, RF side](images/divider.png)

## How the box goes together

- The audio board and the RF board are both 159 mm wide and slide into the box's slots. Use the same pair of slots for both: the fourth slot up from the bottom.
- The audio board sits against the front plate and the RF board against the rear plate. The divider stands between their inner edges. That fills the box with about 1 mm to spare, so the audio board can't slide back when you plug something in.
- The SO-239s bolt to the outside of the rear plate with M3 screws. Two of the screws on each one also hold the ground lugs that go to the RF board.
- The SMA nut tightens against the rear plate.
- The RX ENABLE hole is 6.5 mm, for a toggle switch with a 1/4 inch bushing.

All three boards are copper on both sides, for shielding. The copper stays clear of the SPEAKER A hole, because some speaker outputs drive both wires. 

## Divider

1. Solder the bare pads on the RF board's back edge to the bare pads on the divider, on both faces of the RF board. The divider then stands upright by itself.
2. Fit C1 to C5, which are 1 nF, 1206 size. They short RF on the control wires to the divider. Fit J1 on the RF side and J2 on the other side.
3. Run one 6-wire cable from the RF board to J1, and another from J2 to the audio board. Pin 1 is +5 V at every connector. Make the audio cable about 100 mm long, so you can plug it in before sliding the audio board home.
4. The rear plate, RF board and divider go in from the rear as one piece. The audio board goes in from the front.

**Grounding to the box:** the box is anodized, which insulates, and the plates sit on plastic bezels. For the divider to shield well, scrape the inside of the box to bare metal where the divider's edge sits, and bridge the gap with copper foil tape. There is about 0.5 mm of gap at the top and bottom, and about 1 mm at each side plus the open board slots. Try it without the tape first. If transmitting causes hum or USB dropouts, add the tape.

## Metal plates instead

The front and rear plates can also be cut from aluminum. The `metal` folder has a DXF cutting file and a drawing with notes for each one:

- Front: [DXF](metal/front-plate.dxf), [drawing](metal/front-plate-drawing.pdf)
- Rear: [DXF](metal/rear-plate.dxf), [drawing](metal/rear-plate-drawing.pdf)

Use 1.5 or 1.6 mm (0.063 inch) sheet. Hammond's own plates are 1.5 mm and the circuit-board ones are 1.6 mm, so the jacks reach through the same way. The divider stays a circuit board, because it solders to the RF board.

| | Circuit board | Metal |
| --- | --- | --- |
| Strength | Fine for a bench or shelf | Stiffer, better if cables pull on the jacks |
| Shielding | Copper on both sides | About the same. The gaps at the plastic bezels and the jacks limit both |
| SPEAKER A hole | 7 mm, with no copper around it | 9 mm, so the jack's metal bushing can't touch the plate |
| Corner screws | Stand proud | Sit flush, if the shop can countersink sheet this thin |
| Labels | Printed on | Engraving or stick-on labels, at extra cost |

- **Finish:** order bare aluminum or a conductive chromate finish, often sold as chem film or Alodine. Anodizing, paint and powder coat insulate. If you use one of those, mask or scrape the metal under the SO-239 flanges, the SMA nut and the corner screws.
- **Keep the SO-239 ground lugs.** The flanges ground to a metal plate, but the RF board still needs its own short ground beside each center pin.
- **Speaker plug:** use one with a plastic body. A metal body could touch the plate and ground the speaker return.
- **Thin strips:** the narrowest metal is about 1.6 mm, at the corner holes and between the SERIAL and USB holes. Some laser shops ask for twice the sheet thickness, so ask before ordering. A milling shop should have no trouble.
- **No countersink:** if the shop can't do it, use pan-head screws with the same thread as the box's.

Order metal plates only after the fit check. The circuit-board plates are cheap enough to use as a trial fit first.

## Ordering

Two layers, 1.6 mm FR-4, no assembly. The plates are 164.8 × 50.9 mm and the divider is 153 × 46 mm.

Print all three at full size and check these with the real box and jacks first:

1. **Height of the holes:** they assume the slot positions scaled from Hammond's drawing.
2. **SO-239 holes:** they assume the center pin is 3.4 mm thick and rests on top of the RF board.
3. **USB-C hole:** 12.6 × 7 mm, so the cable's plastic body fits into it. The jack sits about 1 mm behind the front face. Bulky plugs may not fit.
4. **Corner screws:** the holes are 3.8 mm and not countersunk, so the box's flat-head screws will stand proud.

KiCad 9.0.9 reports no design rule errors. It gives two warnings per plate because the copper isn't connected to a circuit, and none for the divider.
