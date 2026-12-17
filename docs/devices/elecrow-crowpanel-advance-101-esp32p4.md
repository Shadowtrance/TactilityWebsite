---
title: "Elecrow CrowPanel Advance 10.1\" ESP32-P4"
vendor: Elecrow
sdcard: true
recommended: false
community: false
incubating: false
installer:
  - id: elecrow-crowpanel-advance-101-esp32p4-v1
    label: V1.2 / V1.3
  - id: elecrow-crowpanel-advance-101-esp32p4-v2
    label: V2.0
---

An ESP32-P4 board with a 10.1" 1024x600 touch display, 16 MB of flash and 32 MB of PSRAM.

## Hardware variants

The hardware version is printed on the back of the board. Each version needs its own firmware:

- V1.2 and V1.3: ESP32-P4 with chip revision v1
- V2.0: ESP32-P4 with chip revision v3

## Feature support

| Feature | Status | Notes |
|-|-|-|
| Display | ✅ | `EK79007`, see known issues |
| Touch | ✅ | `GT911` |
| Backlight control | ✅ | Brightness control |
| Wi-Fi | ✅ | Via the ESP32-C6 |
| Bluetooth | ✅ | BLE via the ESP32-C6 |
| SD card | ✅ | |
| Speaker | ✅ | V1.2 and V1.3: `NS4168` amplifier. V2.0: `ES8311` codec. |
| Microphone | ✅ | V1.2 and V1.3: PDM microphone. V2.0: `ES7210` codec. |
| Power status | ✅ | Battery voltage, charge level and charging state. Not tested on V2.0. The charge level is a rough estimate while charging. |
| Wireless module | 🚧 | |

## Known issues

- Display: a slight flicker is visible on some colors and gray levels. It also happens with the factory firmware. White and dark areas don't flicker. Switching to light mode in the Appearance settings removes the flicker.

## Links

- [Official documentation](https://www.elecrow.com/wiki/CrowPanel_Advanced_10.1inch_ESP32-P4_HMI_AI_Display_1024x600_IPS.html)
- [GitHub](https://github.com/Elecrow-RD/CrowPanel-Advanced-10.1inch-ESP32-P4-HMI-AI-Display-1024x600-IPS-Touch-Screen)
