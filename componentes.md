# Components

Quantities are for one R15 with the Flyrobo smooth pulley conversion.

## Motion and pen lift

| Component | Qty | Specification |
| --- | ---: | --- |
| Stepper motor | 2 | PR42HS40-1504 NEMA 17, 1.5 A per phase, 5 mm D shaft. Include both motor leads. |
| Hard chrome shaft | 4 | Ø8 × 400 mm, two per axis |
| LM8UU linear bearing | 7 | Ø8 bore × Ø15 outer diameter × 25 mm. Four on Y, three on X. |
| GT2 drive pulley | 2 | 20T, 5 mm bore, for 6 mm belt. Include grub screws. |
| GT2 toothed idler | 6 | 20T, 3 mm bore, for 6 mm belt. Verify flange and overall width. |
| Flyrobo smooth idler | 2 | 3 mm bore, for 6 mm GT2 belt. One two-pack. [B0HJMM3PVC](https://www.amazon.in/dp/B0HJMM3PVC) |
| Smooth idler axle stack | 2 sets | M3 × 16 button-head screw, M3 nut, and 3.2 × 5 × 0.5 mm inner-race shim per pulley |
| GT2 open belt | 5 m stock | 6 mm wide, 2 mm pitch. Start with two continuous 2 m strips. |
| MG90S servo | 1 | Include horn, lead, and spline screw |
| Captive steel pin | 1 | Ø3 × 40 mm |
| Compression spring | 1 | Target Ø4 × 20 mm, wire Ø0.30 mm |
| Pen and grip pad | 1 each | Nominal Ø11 mm barrel and Ø8 × 0.5 mm rubber pad |
| MDF sheet | 4 | 300 × 450 × 5 mm before cutting. Bond into a 600 × 450 × 10 mm deck. |
| Feet | 12 | Adhesive rubber, Ø16 × 12 mm nominal |

The Flyrobo conversion omits the two 625RS bearings and their S15 sleeves and S16 rings. Check actual pulley dimensions and the screw and shim contact before assembly. Use the FreeCAD assembly for remaining M3 lengths, nuts, and washers.

## Electronics

| Component | Qty | Specification |
| --- | ---: | --- |
| ESP32 DevKit V1 | 1 | 30-pin board with ESP32-WROOM-32 |
| A4988 module and heatsink | 2 each | One module per motor |
| VMOT capacitor | 2 | Design selection 100 µF, 100 V, Ø12.5 × 20 mm, 5 mm lead spacing |
| Optical endstop and leads | 2 sets | Robu 12078 reference, one switch per axis |
| Buck regulator | 1 | XY-3606 design selection. Confirm the actual module's ratings and output. |
| Regulated supply | 1 | 24 V, 3 A design selection. Verify polarity, connector and continuous rating. |
| Carrier or perfboard | 1 | 100 × 70 × 1.6 mm, 92 × 62 mm mounting centers |
| Socket strips | 2 × 15-pin, 4 × 8-pin | Controller and driver sockets |
| USB data cable and servo extension | 1 each | Match the controller USB connector. Nominal servo extension 600 mm. |
| Wiring, terminals, and cable ties | As needed | Include motor and signal leads, power wiring, strain relief, and actuator power disconnect. |

## Printed parts

| Part | Description | Current plate | Qty |
| --- | --- | --- | ---: |
| Y15 | Closed-end Y socket | Black | 4 |
| G15L, G15R | Left and right Flyrobo gantry trucks | Black | 1 each |
| M15, M16 | Left and right motor arches | Black | 1 each |
| I15 | Front return mount | Black | 2 |
| K15 | CoreXY saddle and X bearing holder | Black | 1 |
| H06 | Circular pressure pad | Black | 1 |
| H07 | Captive pin spring bridge | Black | 1 |
| H02 | Height thumbwheel | Orange | 2 |
| H03 | Lift guide and servo flange | Orange | 1 |
| H04 | Blind-socket pen yoke | Orange | 1 |
| H05 | Pen pressure thumbwheel | Orange | 1 |
| K16 | Belt pressure bar | Orange | 1 |
| | **Total** | | **19** |

See [printing and colors](docs/printing.md) for the poster layout.
