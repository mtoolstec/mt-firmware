# GAT562 for Flipper Zero

This community target builds Meshtastic 2.8.4 for the GAT562 RF40 carrier for Flipper Zero. It uses the shared GAT562 board definition and the RAK4631 compatibility identifier. Select `gat562_flipper_uart` when building for this board.

## Build with PlatformIO Core

```sh
git clone --recurse-submodules -b gat562-flipper-zero https://github.com/mtoolstec/mt-firmware.git
cd mt-firmware
pio run -e gat562_flipper_uart
```

Look for `firmware-gat562_flipper_uart-*.uf2` in `.pio/build/gat562_flipper_uart/`. Use only with the matching GAT562 bootloader and S140 6.1.x. Back up node settings privately before changing firmware. Connect a suitable antenna and select the correct region before transmitting.

## Hardware and settings

- Flipper PB6 TX connects to module P0.19 RX. Flipper PB7 RX connects to module P0.20 TX. The Serial Module defaults to PROTO at 115200 baud, with echo off and a 250 ms timeout. Bluetooth remains available.
- Existing settings are retained except for the early reversed RX 20 / TX 19 mapping. If the Serial Module was previously disabled, enable it and check the PROTO settings.
- The buzzer uses P1.01. Configure External Notification in the client. GPS, display and external flash are disabled for this target.
- Shared changes cover ringtone persistence and remove pairing PINs from two nRF52 log messages. These changes also apply to other builds using the affected code.

Base commit `9a115bf174697d2f37a17d2097db6aa4c3581093`. This branch follows the upstream GPL-3.0 license. For any binary release, publish the matching source revision and build instructions alongside it.
