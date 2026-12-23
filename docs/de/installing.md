---
title: "Installation"
description: "Installiere Tactility mit dem Web-Installer auf deinem ESP32-Gerät, flashe ein Release manuell oder nutze es auf einem Computer mit Linux oder macOS."
options:
  - title: Web-Installer
    text: Installiere Tactility direkt aus dem Browser. Keine Tools nötig.
    label: Web-Installer öffnen
    url: https://install.tactilityproject.org/?lang=de
    primary: true
  - title: Releases
    text: Lade die Firmware für dein Gerät herunter und flashe sie selbst, wie unten beschrieben.
    label: Release herunterladen
    url: https://github.com/ByteWelder/Tactility/releases
  - title: Desktop
    text: Nutze Tactility auf einem Raspberry Pi oder einem anderen 64-Bit-Linux-Computer oder probiere es mit dem Simulator unter Linux oder macOS aus.
    label: Für den Desktop herunterladen
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## Manuell flashen {#manual-flashing}

Stelle nach dem Herunterladen eines Releases sicher, dass [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html) installiert ist.

Starte das Flash-Skript:

:::: tabs

::: tab Linux / macOS

Flashe dein serielles Gerät (oft `ttyACM0` oder `ttyUSB0`):

```bash
./flash.sh /dev/ttyACM0
```

Fehlerbehebung:

- Bei einem Fehler wie 'function: not found' prüfe, ob dein `bash` ein Alias für eine andere Shell ohne Unterstützung für Funktionen ist (etwa dash). Falls ja, lass den Alias auf das echte bash zeigen oder starte den Befehl oben direkt mit dem absoluten Pfad zu deinem bash (z. B. `/usr/bin/bash ./flash /dev/ttyACM0`).
- Bei einem Fehler wie 'No such file or directory [...] stub_flasher_32s3.json' deinstalliere esptool und installiere es mit pip/pip3 neu. Manche Paketmanager (etwa apt) [haben nicht die neuesten Binärdateien](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168) für den S3.

:::

::: tab Windows

Flashe unter Angabe des `COM`-Ports:

```powershell
flash.ps COM3
```

:::

::::

## Desktop und Simulator {#desktop-and-simulator}

Tactility läuft auch auf Computern, ganz ohne ESP32-Gerät:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): Tactility auf einem Raspberry Pi (64-Bit-Betriebssystem) oder einem anderen 64-Bit-Linux-Computer, im Fenster, im Vollbild oder als einziges Programm auf dem Bildschirm. Es nutzt WLAN, Bluetooth, Akku und GPIO des Computers.
- [Simulator](https://docs.tactilityproject.org/main/os-development/simulator/): Probiere Tactility und seine Apps unter Linux oder macOS aus, mit nachgebildeter Hardware.

Die Downloads findest du auf diesen Seiten (Englisch).

## Entwicklungs-Builds {#development-builds}

Wenn du bei GitHub angemeldet bist, findest du dort einige Builds. Sie sind aber nur wenige Tage oder Wochen nach dem Build verfügbar:
- [Firmware-Builds](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [SDK-Builds](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(Die ZIP-Dateien findest du ganz unten auf der Seite.)
