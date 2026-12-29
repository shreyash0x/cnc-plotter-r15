# Printing and colors

The two supplied STLs are grouped plates with millimetre dimensions. Preserve their orientation and print one copy of each plate at 100% scale.

| PETG plate | Pieces | Walls | Infill | Material with supports and brim | Slice estimate |
| --- | ---: | ---: | ---: | ---: | ---: |
| Black | 13 | 2 | 13% | 132.14 g | 57 h 23 min |
| Orange | 6 | 4 | 30% | 20.77 g | 9 h 06 min |

The digital check used PrusaSlicer 2.9.8, a 220 × 220 mm bed, a 0.20 mm nozzle, 0.12 mm layers, and a 0.14 mm first layer. Both plates are closed meshes and all 19 pieces have toolpaths. Check the roughly 7 mm Y15 bridges and the supports underneath the H07 tabs. See the [slice report](../STL/Slice%20check.html) for per-part results.

The poster uses graphite for the fixed structure and translucent orange for all three linear-bearing housings. To print that layout, move **G15L, G15R, and K15** from the black plate to the orange plate, then reorient as needed and slice both plates again. The current STLs and existing quote still contain the earlier grouping.

The quote comparison targeted 3 walls, 5 top and bottom layers, and 20% gyroid for black, with 4 walls, 5 top and bottom layers, and 30% gyroid for orange where the service exposed those controls. These settings differ from the checked profiles above. Confirm the pulley seats and retaining tabs with the provider's nozzle and process.
