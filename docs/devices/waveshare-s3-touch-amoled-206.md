---
title: "Waveshare ESP32 S3 Touch AMOLED 2.06\""
vendor: Waveshare
sdcard: true
recommended: false
community: false
incubating: false
---

An ESP32-S3 board with a 2.06" 410x502 AMOLED touch display, an IMU, a real-time clock, 32 MB of flash and 8 MB of PSRAM.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| SD card | ✅ | |
| Touch | ✅ | `FT3168` |
| Backlight control | ✅ | Brightness control of the `SH8601` panel |
| IMU | ✅ | `QMI8658`, used for auto-rotate |
| Real-time clock | ✅ | `BM8563` |
| Power status | ✅ | `AXP2101` |
| Speaker | 🚧 | `ES8311` - Speaker output not working |
| Microphone | 🚧 | `ES7210` - Not verified because speaker output isn't working |
| USB Mass Storage | ✅ | |
| Bluetooth | ✅ | BLE |

## Links

- [Product page](https://www.waveshare.com/esp32-s3-touch-amoled-2.06.htm)
- [Official documentation](https://www.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-2.06)
