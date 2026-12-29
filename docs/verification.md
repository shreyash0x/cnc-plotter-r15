# Control and verification

## What has been checked

- The desktop FreeCAD assembly reopened with both Flyrobo idlers and no invalid-object errors. A nominal-pose overlap check cleared each wheel against its truck, axle, shim and belt.
- The broader Flyrobo model was sampled across the page, during parking, and at pen-lift poses. Those models do not measure actual print fit, whether an idler binds under clamp load, or how the built frame vibrates.
- MuJoCo drive tests exercised 300 mm/s travel. On the original R15 torque sweep, 300 mm/s at 400 mm/s² had about 2.01× added-load margin at 18 effective volts and 1.01× at 16 effective volts. These are modeled effective voltages, with a nominal 24 V supply in the design.
- The bench controller currently caps normal moves at 50 mm/s and docking at 35 mm/s. A 300 mm/s 45° CoreXY move calls for about 34 kHz on the faster motor at 80 microsteps per millimetre. Physical validation of that speed and timing remains pending.

## Run the local simulation

In PowerShell on the project workstation:

```powershell
& 'D:\plotter\LiveR15\Run.cmd'
```

Use arrows to jog, Shift with arrows for finer movement, P for pen lift, and Home for centering. The simulator is a mechanical display and does not drive the hardware.

The ESP32 commissioning firmware starts locked. Check the controller guide and the actual board and switch levels before powering actuators. The render is a visual reference and does not define electrical wiring or cable length.
