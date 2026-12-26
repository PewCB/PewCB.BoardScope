# BoardScope hardware build

BoardScope scans a PCB by moving it beneath a fixed USB microscope. The microscope stand and the CoreXY frame share a base so they stay aligned during a scan.

## What to buy

- **XY stage.** The build uses [Lehaiver’s CoreXY Frame (v2.0)](https://www.thingiverse.com/thing:2138286). Search AliExpress for `CoreXY Frame v2.0 kit`. Compare the kit’s extrusion slots, rail carriage and included hardware against the original design and the toolhead CAD before ordering.
- **Microscope.** Search AliExpress for `300x 400x USB UVC PCB microscope ring light stand`. Look for the bench style shown in the build video, with a camera on top of a vertical zoom lens, a ring light below and a height-adjustable post stand with a flat base plate. The build uses a 4K USB microscope. Confirm that the camera streams over USB as a Windows UVC device at the resolution you want. Advertised magnification is a search term. Working distance, field of view and USB capture resolution determine whether a scope fits your build.
- **Motion controller.** The build uses an ESP32-S3 running FluidNC with two TMC2209 stepper drivers. The [stage configuration](../configs/fluidnc/config.yaml) and [wiring and calibration notes](../configs/fluidnc/STALLGUARD.md) describe this build’s setup. Match the pin assignments, directions, travel and homing settings to your own hardware.

## Print and assemble

1. **Frame-to-base mounts.** Print four copies of the [frame-to-microscope-plate mount](BoardScope_mount_x4.step). If your slicer needs STL or 3MF, export the STEP body in CAD first. Check the hole spacing against your microscope base plate before printing the full set. Use the mounts to fasten the CoreXY frame to the microscope base plate.
2. **Toolhead.** Open the [toolhead STEP assembly](BoardScope_toolhead.step) in CAD. It includes the MGN12H carriage and belt clamps for assembly context. Export the custom toolhead body separately for printing, fit it to the moving carriage, and secure the PCB flat on the moving platform.
3. **Align and test.** Aim the microscope straight down at the PCB. Check that the PCB, fasteners and cables clear the lens, ring light and frame throughout the intended travel. Verify the stage directions and travel limits with short jogs, then set the board center and follow the [capture and calibration instructions](../README.md#capture-scale-and-defaults).
