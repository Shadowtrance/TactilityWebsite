---
title: "Guition JC1060F570C-I-W-Y"
vendor: Guition
sdcard: true
recommended: true
community: false
incubating: false
---

An ESP32-S31 board with a 7" 1024x600 touch display, 16 MB of flash and 16 MB of PSRAM.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| Display | ✅ | 7" 1024x600 `JD9165` RGB panel |
| Touch | ✅ | `GT911` |
| Backlight control | ✅ | Brightness control |
| Wi-Fi | ✅ | |
| Bluetooth | ✅ | BLE |
| SD card | ✅ | |
| USB Mass Storage | ✅ | |
| Speaker | ✅ | `ES8389` |
| Microphone | ✅ | `ES8389` |
| Real-time clock | ✅ | `RX8025T`, needs a CR1220 battery to keep the time without power |
| Power status | ✅ | Battery voltage via ADC (untested) |
| Ethernet | 🚧 | `IP101` |

## Usage notes

- Use a CR1220 coin cell for the real-time clock. Don't use a rechargeable cell such as LIR1220 or ML1220: the board doesn't charge it, and the voltage of an LIR1220 is too high.

## Known issues

- Display: the image can glitch briefly when an app uses a lot of memory bandwidth. ([source](https://github.com/espressif/esp-idf/issues/19552))

## Links

- [GitHub](https://github.com/Guition-JC/Guition)
