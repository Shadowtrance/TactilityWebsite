---
title: "Features"
description: "What Tactility offers: apps, App Hub, Wi-Fi, Bluetooth, mesh networking, app development and driver support for ESP32 devices."
toc: true
---

Tactility turns ESP32 hardware into a small computer with a real operating system: a launcher, apps, settings, file management and connectivity, all ready to go.
Install it from your browser, then add apps from the App Hub or build your own.

## Runs on hardware you can buy today

More than 40 devices are supported out of the box, from handhelds with keyboards like the LilyGO T-Deck to tablets like the M5Stack Tab5 and various panels from Guition and Elecrow.
See [Supported Devices](supported-devices.md) for the full list.

- **Easy to install**: flash Tactility with the [Web Installer](https://install.tactilityproject.org/). No toolchain needed.
- **Many types of input**: touchscreens, keyboards, trackballs, encoder wheels and plain buttons all work.
- **Graphical or headless**: use the full user interface, or run without a display. You can change how the device boots and start the app you need automatically.

## Apps included

Tactility comes with the apps you need to use and explore your device:

- **Files**: browse, create, copy and move files and folders on the internal storage and SD card.
- **Terminal**: a full VT220/xterm-compatible terminal with 256 colors, scrollback and up to 4 virtual consoles. Its built-in shell has pipes, scripting, history and Tab completion. It runs native apps and shell scripts straight from the SD card, and full-screen apps like vi.
- **Mesh**: Chat in public or private channels, or with your contacts.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** and more.
- **Settings** for Wi-Fi, Bluetooth, the device appearance and much more.

## App Hub

Install more apps straight from the device with the App Hub. Examples include a calculator, serial console, GPIO monitor, e-book reader, to-do list and games like Snake, Breakout and 2048.

## Speaks your language

Tactility is translated into many languages, and supports a variety of character sets: from accented Latin to Chinese, Japanese and Korean.
The setup runs in your language from the first boot.
Pick a language during setup or in the settings, and its language pack downloads over Wi-Fi, including any font it needs. You can also install a pack from an SD card.
Apps can ship their own translations too.

## Updates

Tactility checks for new versions and tells you when one is ready.
On supported devices, it downloads and installs the update over Wi-Fi, checks the download and restarts into the new version.
On other devices, you install it with the [Web Installer](https://install.tactilityproject.org/).

## Connectivity

- **Wi-Fi**: connect to a network.
- **Bluetooth**: Bluetooth Low Energy on supported devices.
- **Mesh networking**: join [Meshtastic](https://meshtastic.org) and [MeshCore](https://meshcore.co.uk) networks on devices with a LoRa radio or via ESP-NOW.
- **GPS**: connect a GPS module to get your location, and the clock sets itself from GPS time.
- **Time**: set the time zone, and keep the right time from a hardware clock (RTC) or GPS.
- **Web dashboard**: manage your device from a browser. Upload and download files, install and run apps, and view system information.
- **USB**: use the device as a USB drive to copy files from your computer. Some devices can also act as a USB host for keyboards, storage and MIDI devices.

## Build your own apps

- **Apps on an SD card**: build graphical or terminal apps, put them on an SD card and run them. No need to rebuild the firmware.
- **Not just apps**: Downloadable app packages can contain driver modules or background services that are always available after boot.
- **LVGL or raw pixels**: use [LVGL](https://lvgl.io) for consistent user interfaces, or push pixels directly to the display with the core display driver for even higher performance rendering.
- **Install over Wi-Fi**: enable the "Development" feature in the settings to install and run apps from your PC over Wi-Fi. You can also transfer files or open a remote terminal/shell.
- **PC simulator**: build and test on Linux, macOS, or Windows with WSL, without flashing a device. The simulator has multiple device profiles, so you can change the display size and launcher appearance.
- See the [developer documentation](https://docs.tactilityproject.org) to get started.

## Hardware and drivers

Tactility makes it easier and safer to use low-level protocols such as I2C, SPI and UART.
Drivers share common interfaces for displays, touch, keyboards, GPS, audio, power and more, so apps work across devices.
Devices are described with device trees, which makes it straightforward to add support for your own hardware.

## Privacy-friendly

Tactility has no telemetry.
Location services are optional: turn them on for features like automatic time zone selection, or for apps that use your location. You choose between approximate (about 3 km) and precise location.
Updates, language packs and App Hub apps download from the Tactility CDN, which runs on Cloudflare. Apart from that, the only third-party service Tactility uses is IP geolocation, and only while location services are on.

When Tactility crashes, it reboots and shows a QR code.
The QR code opens a web page with the crash details, but no data is sent to the developers. You're welcome to email the crash report, though!
