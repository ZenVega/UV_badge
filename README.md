# UV'ill be toast!

A toast-shaped PCB badge that measures UV radiation and tells you how burnt you are about to get. Press and hold the button, and a column of eight LEDs lights up behind increasingly charred slices of bread. It is fully analog: no microcontroller, no firmware.

<img src="images/boards.jpg" alt="Five toast-shaped UV badge PCBs fanned out on a terrazzo surface" width="600">

## The toast scale

<img src="images/front.png" alt="Front artwork: a toaster in sunglasses launching slices of toast, each labelled with a burn level" width="400">

*Front artwork, generated from the KiCad PCB file.*

| LED | Color | Level |
| --- | --- | --- |
| D8 | red | Pompeii |
| D7 | red | Forgotten Bagel |
| D6 | red | Smoke Alarm |
| D5 | orange | Charcoal Dusting |
| D4 | orange | Over-Toasted |
| D3 | orange | Butter Melter |
| D2 | yellow | Lightly Golden |
| D1 | yellow | Warmed Bread |

The LEDs work as a bar graph: more UV lights more of them, from the bottom up. The scale is for fun. Don't rely on it for sun safety.

## How it works

```
2xAAA -> button -> 5 V boost -> powers everything below

UV photodiode -> transimpedance amp -> 8 comparators -> 8 LEDs
                                            ^
                              resistor ladder (RV1, RV2)
```

- **Power** (`power_supply.kicad_sch`): an MT3608 boost converter turns the 2xAAA pack into 5 V. The button (SW3) is in series with the battery, so the badge only draws power while pressed.
- **Sensor** (`uv_sensor_amp.kicad_sch`): a GUVA-S12SD photodiode (240–370 nm) feeds an LMV321A transimpedance amplifier with 6.8 MΩ of feedback. At the datasheet's typical 26 nA per UV index point, that is about 0.18 V per point.
- **Display** (`led_controller.kicad_sch`): two LM339 quad comparators compare that signal with eight thresholds from a resistor ladder. Each comparator switches one LED.

The sensor and all other parts except the button are on the back, so **the back must face the sun** while measuring.

<img src="images/back.jpg" alt="Back of an assembled badge with the components, UV sensor and 2xAAA battery holder" width="400">

*Assembled back, with the sensor on the right below TP2 and the 2xAAA pack at the bottom.*

## Calibration

Two trimmers set the ends of the threshold ladder:

- **RV1** (10 kΩ) mainly moves the bottom of the scale.
- **RV2** (20 kΩ) mainly moves the top.

They interact, so go back and forth between them. With both centered, the calculated thresholds run from about 0.9 V to 2.2 V, or roughly one UV index point per LED. Measure the amplifier output at **TP1**; TP2 is the amplifier's high-impedance input.

Step-by-step instructions, with target voltages and a check in the sun, are in [`CALIBRATION.md`](CALIBRATION.md).

## Building one

The board is 2-layer, 1.6 mm thick and about 83 × 118 mm. Passives are mostly 0805, with hand-soldering pads for the resistors.

- **Gerbers:** `gerbers/uv_badge.zip`
- **BOM:** `PCB/UV_badge.csv`
- **Source:** open `PCB/UV_badge.kicad_pro` in KiCad 10. Custom footprints and symbols are in `PCB/libs/`.

Before connecting batteries, check the orientation of U4, D12 and C1. For first power-up, use a bench supply at 3.0 V with a current limit of about 150 mA, and check the 5 V rail first. [`debug.md`](debug.md) has troubleshooting notes from an earlier coin-cell build whose boost converter failed.

<img src="images/packaged.jpg" alt="Finished badge in a holographic zip bag" width="400">

*Bagged and ready to give away.*

## Repository layout

| Path | Contents |
| --- | --- |
| `PCB/` | KiCad project, BOM and libraries |
| `gerbers/` | Fabrication outputs |
| `datasheets/` | Component datasheets |
| `svg/` | Source artwork for the board layers and outline |
| `images/` | README images |

## License

[MIT](LICENSE)
