---
title: "LilyGO T-Lora Pager"
vendor: LilyGO
sdcard: true
recommended: true
community: false
incubating: false
---

An ESP32-S3 handheld with LoRa, GPS, a keyboard, an encoder wheel, a 2.33" 480x222 display, 16 MB of flash and 8 MB of PSRAM.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| SD card | ✅ | |
| Keyboard | ✅ | |
| Encoder wheel | ✅ | |
| Power status | ✅ | `BQ27220` fuel gauge |
| USB Mass Storage | ✅ | |
| GPS | ✅ | GNSS via `MIA-M10Q` |
| Haptics | ✅ | Basic driver support, vibrates on boot |
| LoRa | ✅ | `SX1262` |
| Mesh networking | ✅ | MeshCore, Meshtastic |
| Battery charger | ✅ | TI `BQ25896` |
| GPIO expander | ✅ | XINLUDA `XL9555` |
| Bluetooth | ✅ | BLE |
| Backlight control | ✅ | Brightness control |
| Keyboard backlight | ✅ | Off by default |
| Audio | ✅ | Everest Semi `ES8311` |
| NFC | 🚧 | `ST25R3916` |
| Smart sensor | 🚧 | Bosch `BHI260AP` |
| Real-time clock | 🚧 | NXP `PCF85063A` |
| Touch | ❌ | No touchscreen |

## Usage notes

`SYM` is the yellow button in the lower-left corner.

| Keys | Result |
|-|-|
| `SYM` + `SPACE` | `TAB` |
| `SYM` + `ENTER` | `ESC` |

## Links

- [Product page](https://lilygo.cc/products/t-lora-pager)
- [Wiki](https://wiki.lilygo.cc/get_started/en/LoRa_GPS/T-LoraPager/T-LoraPager.html)
