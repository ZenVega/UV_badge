# Calibration

Calibration sets which UV index (UVI) lights the first LED (D1) and which lights the last one (D8). The six LEDs in between space themselves evenly.

There are two parts: set the two trimmers at the bench, then check the result in the sun. The bench part alone gives a usable badge. The scale stays approximate either way, so **don't rely on it for sun safety**.

## What you need

- Multimeter, small screwdriver, and full batteries or a 3.0 V bench supply
- For the sun check: a clear, sunny day and a reference UVI, from a UV meter or a local live reading (a forecast works, but is less exact)

## Where to measure

Seen from the back, battery at the bottom. The black probe goes on battery minus (the `-` pad of BT1) for every measurement.

| Voltage | Red probe on |
| --- | --- |
| 5 V rail | Stripe end of D12 |
| **V1**, threshold of D1 | RV1, the single pad on the **right** |
| **V8**, threshold of D8 | RV2, the **upper left** pad |
| **Sensor** | TP1, also reachable from the front (upper of the two holes) |

Don't use TP2. It is the amplifier's sensitive input, and touching it disturbs the reading.

**Hold the button for every measurement**, otherwise the badge is off.

## 1. Set the trimmers

1. Check the 5 V rail. It should read about 5.0 V. If not, stop and see [`debug.md`](debug.md).
2. Pick a range. The first row is a good default:

   | D1 to D8 lights at | Set V1 to | Set V8 to |
   | --- | --- | --- |
   | **UVI 3 to 10** | **0.53 V** | **1.77 V** |
   | UVI 4 to 11 | 0.71 V | 1.94 V |
   | UVI 5 to 12 | 0.88 V | 2.12 V |

3. Turn **RV1** until V1 is right.
4. Turn **RV2** until V8 is right. This shifts V1 a little.
5. Repeat steps 3 and 4 until both are within about 0.01 V. Three rounds are usually enough.

The table assumes a typical sensor, which gives about 0.177 V per UVI point at TP1. Yours will differ somewhat, and the sun check corrects for that.

## 2. Check in the sun

1. Cover the sensor completely and measure TP1. It should be close to 0 V. If it isn't, look for flux residue or a solder bridge around D9, U2 and R1.
2. Go outside around midday, away from shade. Don't measure through a window, because glass blocks part of the UV.
3. Hold the badge **flat, with its back facing straight up**. The UV index is defined for a horizontal surface, so don't tilt it toward the sun. Keep your hand and shadow off the sensor.
4. Measure TP1 and note the reference UVI at the same moment.
5. Work out your sensor's value: **k = TP1 voltage ÷ UVI**
6. Work out new targets, then repeat part 1 with them:
   - **V1 = k × UVI for D1**
   - **V8 = k × UVI for D8**

**Example:** TP1 reads 1.14 V at UVI 6, so k = 0.19 V. For a range of UVI 3 to 10, set V1 to 0.57 V and V8 to 1.90 V.

A higher UVI gives a better result. Below about UVI 3, small errors matter too much, so wait for a stronger day.

## Limits

- **D1 can't be set below about 0.40 V**, or roughly UVI 2.3 with a typical sensor. On a winter day in much of Europe the badge staying dark is normal, not a fault.
- The trimmers affect each other, so not every pair of targets is reachable. For one UVI point per LED, k has to be between about 0.17 and 0.23 V. If RV2 hits its end stop, leave it there and set V1 with RV1. D1 is then right, and D8 is a little off.

## If something is off

| Symptom | Likely cause |
| --- | --- |
| No LEDs in strong sun, TP1 near 0 V | D9 reversed, or the front of the badge is facing the sun |
| No LEDs, but TP1 is above V1 | An LED or comparator fault, see [`ORIENTATION.md`](ORIENTATION.md) |
| All LEDs on with the sensor covered | TP1 is stuck high: check D9, U2 and R1 |
| One LED stays dark while higher ones light | That LED is reversed or badly soldered |
