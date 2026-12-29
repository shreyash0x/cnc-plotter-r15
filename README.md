# PLOT 02 R15

An A4 CoreXY pen plotter with two Flyrobo smooth belt returns, a captive-dowel pen lift, and ESP32 control. The working area is 210 × 297 mm. This package contains the prototype assembly, its two checked PETG plates, and build notes.

![PLOT 02 R15 on a workshop table](docs/workshop.jpg)

| File | Purpose |
| --- | --- |
| [FreeCAD assembly](PLOT02-R15-Flyrobo-B0HJMM3PVC.FCStd) | Assembly with the two Flyrobo return pulleys installed |
| [Black plate](STL/Flyrobo-Black.stl) | 13 pieces, including both revised gantry trucks |
| [Orange plate](STL/Flyrobo-Orange.stl) | 6 pieces for the pen lift and belt clamp |
| [Slice check](STL/Slice%20check.html) | Toolpath previews, material estimates, and bridge checks |
| [Component list](componentes.md) | Purchased hardware and printed parts for one plotter |
| [Build and fit checks](docs/assembly.md) | Pulley dimensions, belt routing, and assembly checks |
| [Printing and colors](docs/printing.md) | Validated slice settings and the poster color layout |
| [Control and verification](docs/verification.md) | Control limits, simulator launch, and model results |
| [Render gallery](docs/renders.md) | High-resolution views and asset credits |

## Gallery

| Front-left view | Overhead layout |
| --- | --- |
| ![Front-left three-quarter render of the R15 on its worktable](docs/front-left.jpg) | ![Overhead render showing the R15 belt path, carriage, and electronics](docs/overhead.jpg) |

![Close-up of the ESP32, stepper drivers, buck converter, and zip-tied cables](docs/electronics.jpg)

The 300 mm/s figure is a design target for pen-up travel. The motion model reached that speed in simulation. The supplied bench firmware caps normal moves at 50 mm/s. Physical high-speed testing remains pending.

Project repository · [cnc-plotter-r15 on GitHub](https://github.com/shreyash0x/cnc-plotter-r15)
