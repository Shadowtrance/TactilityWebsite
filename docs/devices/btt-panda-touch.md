---
title: "BigTreeTech Panda Touch & K Touch"
vendor: BigTreeTech
sdcard: false
recommended: false
community: true
incubating: false
---

An ESP32-S3 touchscreen controller for 3D printers with a 5" 800x480 touch display, 16 MB of flash and 8 MB of PSRAM.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| USB host | ✅ | Via the USB-A port |
| External I2C | ✅ | Rear JST PH 2.0 header: GPIO-4 (SDA), GPIO-3 (SCL) |
| Bluetooth | ✅ | BLE |
| Touch | ✅ | `GT911` |
| Backlight control | ✅ | Brightness control |
| USB Mass Storage | ✅ | Possible with USB Host via the USB-A OTG host/device port |
| SD card | ❌ | Not present on the hardware, see USB Mass Storage |

## Links

K Touch:

- [Product page](https://biqu.equipment/products/bigtreetech-k-touch)
- [Official documentation](https://bttwiki.com/Klipper%20Touch.html)
- [GitHub (firmware)](https://github.com/bigtreetech/K-Touch)

Panda Touch:

- [Product page](https://biqu.equipment/products/bigtreetech-panda-touch-5-display-for-bambu-lab-printers)
- [Official documentation](https://bttwiki.com/Panda%20Touch.html)
- [GitHub (firmware)](https://github.com/bigtreetech/PandaTouch)
- [GitHub (ESP-IDF project)](https://github.com/bigtreetech/PandaTouch_IDF)
- [GitHub (PlatformIO project)](https://github.com/bigtreetech/PandaTouch_PlatformIO)
