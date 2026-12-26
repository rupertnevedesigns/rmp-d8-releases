# RMP-D8 Firmware Releases

Official MCU firmware field updates and integration documentation for the Rupert Neve Designs RMP-D8.

## Quick Links

* **[Download Latest Firmware Release](https://github.com/rupertnevedesigns/rmp-d8-releases/releases)**
* **[Firmware Field Update Guide](docs/FIELD_UPDATE_GUIDE.md)**
* **[OSC Protocol Specification](docs/OSC_PROTOCOL.md)**
* **[RMP-D8 Product Page](https://rupertneve.com/products/rmp-d8)**
  
---

## Quick Field Update Overview

1. Download the latest `rmp-d8-mcu-vX.XX.XX-field-update.zip` from the [Releases page](https://github.com/rupertnevedesigns/rmp-d8-releases/releases).
2. Unzip the archive and copy **`image.hex`** directly to the **top-level (root) folder** of an **8 GB or smaller** USB flash drive formatted to **FAT32**.
3. With the RMP-D8 powered **off**, insert the USB flash drive.
4. Press and hold **Channel 1** and **Channel 8** buttons while powering on the unit, then release when you see them **flash**.
5. Wait for the update to finish automatically before powering off or removing the USB drive.

For full details and troubleshooting, see the [Firmware Field Update Guide](docs/FIELD_UPDATE_GUIDE.md).

## Test it out!

Download our ready-to-use **[TouchOSC Control Template (`RMP_D8_OSC.tosc`)](https://github.com)** from the [Latest Release](https://github.com) to test and control your RMP-D8 over OSC.

This 8-channel control surface provides real-time adjustment of preamp gain (`0 dB` to `+60 dB` in `1 dB` steps), `+48V` phantom power, polarity (`POL`), `HPF`, `PAD`, and `LINE` mode, along with connection (`LINK`) and heartbeat (`HB`) status indicators and a global `RESET` button.

### Quick Setup
1. Open **`RMP_D8_OSC.tosc`** in [TouchOSC](https://hexler.net) (macOS, Windows, iOS, or Android).
2. Open **Connections → OSC** and enable **Connection 1**:
   * **Host:** IP address of your RMP-D8
   * **Send Port:** `8000` *(Device RX — user-configurable)*
   * **Receive Port:** `8001` *(Client RX — `+1` offset)*
3. Tap **CONNECT** (`LINK` stays solid when connected; `HB` blinks on each heartbeat).
