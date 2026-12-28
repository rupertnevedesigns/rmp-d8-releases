# RMP-D8 Firmware Field Update Guide

This guide explains how to update the MCU firmware on a Rupert Neve Designs RMP-D8 unit using a USB flash drive.

---

## Requirements

* **USB Flash Drive:** 8 GB or smaller, formatted to **FAT32**.
* **Update Package:** The latest `rmp-d8-mcu-vX.XX.XX-field-update.zip` archive from the [RMP-D8 Releases page](https://github.com/rupertnevedesigns/rmp-d8-releases/releases).

---

## 1. Prepare the USB Flash Drive

1. Format your USB flash drive (8 GB or less) to **FAT32**.
2. Download the latest **`rmp-d8-mcu-vX.XX.XX-field-update.zip`** archive and unzip it on your computer.
3. Copy **`image.hex`** directly to the **top-level (root) directory** of the USB flash drive.
   > **Important:** Do not rename `image.hex` or place it inside a subfolder. The RMP-D8 bootloader requires the file to be named `image.hex` in the root folder of the drive.
4. Safely eject the USB flash drive from your computer.

---

## 2. Run the Firmware Update

1. **Power ON** the RMP-D8 and press the **CONFIG** button once to take note of the current firmware (FW) version on the **SYSTEM** screen.
2. After confirming the current FW version, ensure that the RMP-D8 is **powered off**.
3. Insert the prepared FAT32 USB flash drive into the **FIRMWARE UPDATE** USB port.
4. Press and hold the **Channel 1** and **Channel 8** select buttons while powering on the unit.
5. Release both buttons as soon as you see the button LEDs **flash**.
6. The RMP-D8 will automatically detect `image.hex` in the root folder of the flash drive and begin updating. 
7. The LEDs will stop flashing once the new application code has finished loading. The RMP-D8 will subsequently boot up in standard operating mode.
   > **Important:** Do not power off or remove the USB drive until the update finishes.
8. Press the **CONFIG** button once to verify that the new firmware version has been successfully updated.
8. **Power OFF** the RMP-D8 and remove the USB Flash Drive from the **FIRMWARE UPDATE** USB port.

---

## Troubleshooting

* **Channel buttons continue flashing:** The bootloader could not find a valid update file. Power off the unit, remove the USB drive, and verify that:
  1. The flash drive is **8 GB or smaller** and formatted as **FAT32** (not exFAT or NTFS).
  2. The file is named exactly **`image.hex`**.
  3. `image.hex` is placed in the **top-level (root) directory** of the drive, not inside a folder.
