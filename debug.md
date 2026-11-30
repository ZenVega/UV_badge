What I checked and found correct

- U4 pinout: symbol and footprint both match the MT3608 datasheet: 1=SW, 2=GND, 3=FB, 4=EN, 5=IN, 6=NC.
- Gerbers: the files in gerbers/ were made on Nov 4, after the NCP1402→MT3608 swap, and the copper layer has the MT3608 pin names on U4. So the board wasn't made from the old SOT-23-5 layout.
- Boost circuit: IN and EN go to VIN_SW, SW goes to L1 (22µH) and the D12 anode, and the D12 cathode goes to +5V. That is the standard layout.
- Feedback divider: R19 = 220k (top), R20 = 30k (bottom), so Vout = 0.6 × (1 + 220/30) = 5.0 V.
- Polarities on the PCB: BT1's center pad is GND, which suits a coin cell. C1's + side is on VIN_SW. D12's cathode pad is on +5V.
- DRC: 0 unconnected pads and no clearance errors, only silkscreen overlaps.
- Load: 8 LEDs through 1.5k (about 2 mA each), plus 2× LM339 and an LMV321. That's about 20–30 mA, far below what the MT3608 can supply.

Likely causes, most likely first. All parts are on the bottom (B.Cu), which makes orientation mistakes easy.

1. U4 soldered rotated 180°. IN and GND swap places, so the supply goes in backwards. The chip draws a huge current and smokes within seconds, which matches what you saw. Check the pin-1 dot against the triangle on the silkscreen.
2. Solder bridge between U4 pin 2 (GND) and pin 3 (FB), or R19 open/missing. The chip then sees 0 V on feedback and boosts without limit. The SW pin goes past its ~28 V rating, the internal switch breaks down, and it smokes. This could also have killed C2 and the LM339s.
3. D12 reversed. The inductor's energy has nowhere to go, so the SW pin spikes and U4 dies.
4. R19 and R20 swapped, or wrong values. Measure them. A swap alone would only stop the converter, but a wrong value could set the output too high.
5. C1 (220µF electrolytic) reversed. This would draw a lot of current, though usually the cap gets hot, not U4.

How to debug

- Before you replace U4, check items 1–5 with a loupe and a multimeter. Also measure the resistance from VIN_SW to GND and from +5V to GND with no power applied.
- Power the new board from a bench supply at 3.0 V with the current limit at about 150 mA, not from the coin cell.
- Measure +5V first, before trusting the rest of the board.
- If item 2 happened, check whether C2, the LM339s and the LMV321 survived the overvoltage.

Unrelated design note: a CR2032 can't really run an MT3608 boost. The startup current spikes and switching peaks will pull the cell's voltage down, and the battery will run flat quickly even if everything is assembled right. Consider 2×AAA or a small LiPo for the next revision.

If you tell me how you powered the board (coin cell or bench supply, and at what voltage) and how U4 was oriented, I can narrow this down further.
