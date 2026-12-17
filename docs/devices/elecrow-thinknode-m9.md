---
title: "Elecrow ThinkNode M9"
vendor: Elecrow
sdcard: true
recommended: true
community: false
incubating: false
---

An ESP32-S3 handheld with LoRa, GPS, a keyboard, a 2.4" 320x240 display, 16 MB of flash and 8 MB of PSRAM.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| SD card | ✅ | |
| LoRa | ✅ | Semtech `LR1110` |
| Mesh networking | ✅ | MeshCore, Meshtastic |
| Power status | ✅ | |
| Bluetooth | ✅ | BLE |
| Backlight control | ✅ | Brightness control |
| Buzzer | ✅ | |
| Real-time clock | ✅ | NXP `PCF8563` |
| IMU | ✅ | QST `QMI8658` |
| Magnetometer | ✅ | QST `QMC6309` |
| GPS | ✅ | |
| Keyboard | ⚠️ | Including the D-pad. Most keys can't be held, see known issues |
| GNSS and Wi-Fi scanning | 🚧 | `LR1110` |
| Touch | ❌ | No touchscreen |

## Usage notes

| Key | Result |
|-|-|
| Home | `ESC` |
| Chat | Opens Mesh, unless it is running |
| Map | Opens Maps when it is installed, unless it is running |

## Known issues

- Held keys: the keyboard controller reports a key once when it is pressed and doesn't report when it is released, so holding a key acts as a single press. Only up and down on the D-pad repeat while held. In games, press the other keys repeatedly to keep moving.

## Links

- [Product page (MeshCore)](https://www.elecrow.com/thinknode-m9-meshcore-communication-terminal-with-full-keyboard-2-4inch-lcd-esp32-s3-lr1110-gps-2300mah.html)
- [Product page (Meshtastic)](https://www.elecrow.com/thinknode-m9-meshtastic-communication-terminal-with-full-keyboard-2-4inch-lcd.html)
- [Wiki](https://www.elecrow.com/wiki/ThinkNode_M9_MeshCore_Communication_Terminal_with_Full_Keyboard.html)
