# BoardScope motion controller

The prototype uses an ESP32-S3 Super Mini with two on-board TMC2209 drivers. FluidNC handles CoreXY motion and sensorless homing. BoardScope connects through the module’s native USB serial port.

## Electronics sources

Open [CoreXYController.kicad_pro](CoreXYController.kicad_pro) in KiCad 10 with the standard KiCad libraries installed. The project includes the [main schematic](CoreXYController.kicad_sch), [power sheet](PowerSupply.kicad_sch), [PCB layout](CoreXYController.kicad_pcb), and the local symbol and footprint libraries. See the [scanner controller board scan](https://pewcb.com/scans/) for a view of the physical prototype. The component references are the [TMC2209 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/TMC2209_datasheet_rev1.09.pdf) and the [LMR36520 regulator datasheet](https://www.ti.com/lit/ds/symlink/lmr36520.pdf).

**Fabrication status.** These are editable prototype sources. KiCad 10 reported 77 ERC findings, 8 PCB rule violations and 27 schematic-to-PCB parity findings. Review the power sheet against the layout and resolve the reported connectivity, clearance and footprint issues before generating fabrication files. Verify the actual Super Mini’s power circuitry before connecting motor power and USB at the same time. If the module ties its 5 V header to USB VBUS, isolate VBUS from the host while retaining USB data and ground.

## Wiring and machine configuration

Use the [BoardScope `config.yaml`](../../configs/fluidnc/config.yaml) as the starting point. The following mapping is the one used by our running stage. Check it against the board you assemble.

| FluidNC motor | TMC2209 UART address | STEP | DIR | DIAG |
| --- | --- | --- | --- | --- |
| X motor | 1 | GPIO5 | GPIO4, inverted | GPIO7 |
| Y motor | 0 | GPIO10 | GPIO6, inverted | GPIO9 |

GPIO8 is the shared active-high driver disable. UART1 uses GPIO1 for TX through 1 kΩ to the shared PDN_UART bus and GPIO2 for RX directly from that bus. Use a common signal ground and verify each motor’s coil pairs before connecting it. The driver UART runs at 115200 baud. The [stage calibration notes](../../configs/fluidnc/STALLGUARD.md) cover motor assignment, current, travel limits and StallGuard tuning.

## Choose the FluidNC build

Our ESP32-S3FH4R2 Super Mini has **4 MB of flash**. The FluidNC application grew beyond the space available in either slot of the older 4 MB OTA layout, and the standard `wifi_s3` build uses an 8 MB partition table. We rebuilt FluidNC as `wifi_s3_4m` with one 3 MiB factory application partition and 960 KiB for LittleFS. That leaves room for the larger application, machine configuration and WebUI. Firmware updates use USB because the 4 MB layout has a single application slot.

The custom build is only needed when the regular release and its partition layout do not fit your module. If your module has enough flash for a matching standard build, use the [upstream FluidNC releases](https://github.com/bdring/FluidNC/releases) and [installation guide](https://github.com/bdring/fluidnc-wiki-content/blob/main/installation.md). Choose a release that includes the [merged CoreXY/TMC2209 homing fix](https://github.com/bdring/FluidNC/pull/1910).

## Download and flash the 4 MB build

For the same **ESP32-S3FH4R2 Super Mini with 4 MB flash**, download `boardscope-fluidnc-esp32s3-4mb.bin` and `SHA256SUMS.txt` from the [BoardScope 4 MB firmware release](https://github.com/PewCB/PewCB.BoardScope/releases/tag/fluidnc-s3-4mb-v1). The combined image already contains the bootloader, partition table, FluidNC, WebUI and BoardScope’s `config.yaml`.

Install esptool with `python -m pip install esptool`. Compare the binary’s SHA-256 with `SHA256SUMS.txt` using `Get-FileHash .\boardscope-fluidnc-esp32s3-4mb.bin` in PowerShell. Back up the controller’s configuration and Wi-Fi settings because this full image replaces them. Disconnect motor power and enter ROM download mode by holding BOOT while pressing RESET, then releasing BOOT. Close serial monitors and replace `COM10` with the download-mode port in these commands.

```powershell
python -m esptool --chip esp32s3 --port COM10 flash-id
python -m esptool --chip esp32s3 --port COM10 --baud 115200 write-flash --flash-size 4MB 0x0 boardscope-fluidnc-esp32s3-4mb.bin
```

Confirm that `flash-id` detects 4 MB before running `write-flash`. Restart normally and follow [First startup and BoardScope](#first-startup-and-boardscope). Review the bundled settings before homing a different stage.

## Build from source for the 4 MB Super Mini

1. Install Python, Git and [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/index.html). Clone the [FluidNC fork](https://github.com/ruddy17/FluidNC) and pin the revision below. It includes the 4 MB layout and the homing fix.

   ```powershell
   git clone https://github.com/ruddy17/FluidNC.git
   cd FluidNC
   git checkout 672e482c1d27e7784b547561a6ce640bafb88a64
   ```

2. For a fresh installation, copy your reviewed `config.yaml` into the clone’s `FluidNC/data/` directory before building the combined image. To use the same optional WebUI as our build, follow the [fork’s FigUI instructions](https://github.com/ruddy17/FluidNC/blob/672e482c1d27e7784b547561a6ce640bafb88a64/FORK.md#figui-and-machine-configuration).

   ```powershell
   python -m platformio run -e wifi_s3_4m -t build_merged
   python tools/check_s3_4m_image.py .pio/build/wifi_s3_4m
   ```

3. Back up existing settings before changing the flash layout. Disconnect motor power, close anything using the serial port, and enter ROM download mode by holding BOOT while pressing RESET, then releasing BOOT. Follow the [4 MB flashing instructions](https://github.com/ruddy17/FluidNC/blob/672e482c1d27e7784b547561a6ce640bafb88a64/FluidNC/ld/esp32s3/4MB.md) to install `merged-flash.bin` at `0x0`. On a controller already running this same partition layout, a USB application update can write `firmware.bin` at `0x10000` and preserve LittleFS.

## First startup and BoardScope

1. Restart in normal mode. Use a USB serial terminal or the WebUI to confirm that FluidNC starts and loads `config.yaml`. If uploading the YAML separately, place it at the root of LocalFS, select it with `$Config/Filename=config.yaml`, then restart. Use `$LocalFS/Show=config.yaml` to check the saved file and inspect the startup log for configuration or driver errors.
2. With the stage clear and motor power on, confirm that the startup log reports both TMC2209 drivers. Review the homing directions, travel, current and StallGuard settings for your frame before the first homing attempt. The supplied configuration homes Y down, then X left. Observe both moves and confirm each axis backs off its stop. Check the jogging directions and usable travel with small moves after homing.
3. Close the terminal so it releases the COM port. Launch BoardScope, select the Super Mini’s COM port at 115200 baud, and connect. Set the board center for your stage, then follow the [capture and calibration instructions](../../README.md#capture-scale-and-defaults).
