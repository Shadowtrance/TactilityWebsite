---
title: "Funktionen"
description: "Was Tactility bietet: Apps, App Hub, WLAN, Bluetooth, Mesh-Netzwerke, App-Entwicklung und Treiberunterstützung für ESP32-Geräte."
toc: true
---

Tactility macht aus ESP32-Hardware einen kleinen Computer mit einem echten Betriebssystem: Launcher, Apps, Einstellungen, Dateiverwaltung und Konnektivität, alles sofort einsatzbereit.
Installiere es direkt aus dem Browser und füge Apps aus dem App Hub hinzu oder entwickle deine eigenen.

## Läuft auf Hardware, die du heute kaufen kannst {#runs-on-hardware-you-can-buy-today}

Mehr als 40 Geräte werden direkt unterstützt: von Handhelds mit Tastatur wie dem LilyGO T-Deck bis zu Tablets wie dem M5Stack Tab5 und verschiedenen Panels von Guition und Elecrow.
Die vollständige Liste findest du unter [Unterstützte Geräte](de/supported-devices.md).

- **Einfache Installation**: Flashe Tactility mit dem [Web-Installer](https://install.tactilityproject.org/?lang=de). Keine Toolchain nötig.
- **Viele Eingabemöglichkeiten**: Touchscreens, Tastaturen, Trackballs, Drehgeber und einfache Tasten funktionieren.
- **Mit Oberfläche oder headless**: Nutze die vollständige Benutzeroberfläche oder betreibe das Gerät ohne Display. Du kannst festlegen, wie das Gerät startet, und die benötigte App automatisch starten.

## Mitgelieferte Apps {#apps-included}

Tactility bringt die Apps mit, die du brauchst, um dein Gerät zu nutzen und zu erkunden:

- **Files**: Dateien und Ordner im internen Speicher und auf der SD-Karte durchsuchen, anlegen, kopieren und verschieben.
- **Terminal**: ein vollwertiges VT220/xterm-kompatibles Terminal mit 256 Farben, Scrollback und bis zu 4 virtuellen Konsolen. Die integrierte Shell bietet Pipes, Skripting, Verlauf und Tab-Vervollständigung. Starte native Apps und Shell-Skripte direkt von der SD-Karte, auch Vollbild-Apps wie vi.
- **Mesh**: Chatte in öffentlichen oder privaten Kanälen oder mit deinen Kontakten.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** und mehr.
- **Settings** für WLAN, Bluetooth, das Erscheinungsbild des Geräts und vieles mehr.

## App Hub {#app-hub}

Installiere weitere Apps direkt auf dem Gerät über den App Hub. Dazu gehören zum Beispiel ein Taschenrechner, eine serielle Konsole, ein GPIO-Monitor, ein E-Book-Reader, eine To-do-Liste und Spiele wie Snake, Breakout und 2048.

## Spricht deine Sprache {#speaks-your-language}

Tactility ist in viele Sprachen übersetzt und unterstützt verschiedene Zeichensätze: von Latein mit Akzenten bis zu Chinesisch, Japanisch und Koreanisch.
Die Einrichtung läuft schon beim ersten Start in deiner Sprache.
Wähle bei der Einrichtung oder in den Einstellungen eine Sprache, und ihr Sprachpaket wird über WLAN heruntergeladen, inklusive aller nötigen Schriftarten. Du kannst ein Paket auch von einer SD-Karte installieren.
Auch Apps können eigene Übersetzungen mitbringen.

## Updates {#updates}

Tactility sucht nach neuen Versionen und sagt dir Bescheid, wenn eine bereitsteht.
Auf unterstützten Geräten lädt es das Update über WLAN herunter, installiert es, prüft den Download und startet in die neue Version neu.
Auf anderen Geräten installierst du es mit dem [Web-Installer](https://install.tactilityproject.org/?lang=de).

## Konnektivität {#connectivity}

- **WLAN**: Verbinde dich mit einem Netzwerk.
- **Bluetooth**: Bluetooth Low Energy auf unterstützten Geräten.
- **Mesh-Netzwerke**: Tritt [Meshtastic](https://meshtastic.org)- und [MeshCore](https://meshcore.co.uk)-Netzwerken bei, auf Geräten mit LoRa-Funk oder über ESP-NOW.
- **GPS**: Schließe ein GPS-Modul an, um deinen Standort zu bestimmen. Die Uhr stellt sich dann nach der GPS-Zeit.
- **Zeit**: Stelle die Zeitzone ein und behalte die richtige Uhrzeit dank Hardware-Uhr (RTC) oder GPS.
- **Web-Dashboard**: Verwalte dein Gerät im Browser. Lade Dateien hoch und herunter, installiere und starte Apps und sieh dir Systeminformationen an.
- **USB**: Nutze das Gerät als USB-Laufwerk, um Dateien von deinem Computer zu kopieren. Manche Geräte können auch als USB-Host für Tastaturen, Speicher und MIDI-Geräte dienen.

## Eigene Apps entwickeln {#build-your-own-apps}

- **Apps auf der SD-Karte**: Entwickle grafische oder Terminal-Apps, kopiere sie auf eine SD-Karte und starte sie. Die Firmware muss dafür nicht neu gebaut werden.
- **Nicht nur Apps**: Herunterladbare App-Pakete können Treibermodule oder Hintergrunddienste enthalten, die nach dem Start immer verfügbar sind.
- **LVGL oder direkte Pixel**: Nutze [LVGL](https://lvgl.io) für einheitliche Benutzeroberflächen, oder schreibe Pixel über den Display-Treiber direkt auf den Bildschirm, für noch schnellere Darstellung.
- **Installation per WLAN**: Aktiviere in den Einstellungen die Funktion „Development“, um Apps von deinem PC aus per WLAN zu installieren und zu starten. Du kannst auch Dateien übertragen oder ein Remote-Terminal öffnen.
- **PC-Simulator**: Entwickle und teste unter Linux, macOS oder Windows mit WSL, ohne ein Gerät zu flashen. Der Simulator hat mehrere Geräteprofile, sodass du Displaygröße und Aussehen des Launchers ändern kannst.
- In der [Entwicklerdokumentation](https://docs.tactilityproject.org) (Englisch) erfährst du, wie du loslegst.

## Hardware und Treiber {#hardware-and-drivers}

Tactility macht es einfacher und sicherer, Low-Level-Protokolle wie I2C, SPI und UART zu nutzen.
Treiber teilen sich gemeinsame Schnittstellen für Displays, Touch, Tastaturen, GPS, Audio, Stromversorgung und mehr, sodass Apps auf verschiedenen Geräten funktionieren.
Geräte werden mit Device Trees beschrieben, was die Unterstützung eigener Hardware unkompliziert macht.

## Datenschutzfreundlich {#privacy-friendly}

Tactility hat keine Telemetrie.
Standortdienste sind optional: Schalte sie für Funktionen wie die automatische Zeitzonenwahl ein oder für Apps, die deinen Standort nutzen. Du wählst zwischen ungefährem (etwa 3 km) und genauem Standort.
Updates, Sprachpakete und Apps aus dem App Hub kommen vom Tactility-CDN, das auf Cloudflare läuft. Abgesehen davon ist der einzige Drittanbieterdienst, den Tactility nutzt, die IP-Geolokalisierung, und das nur, solange die Standortdienste eingeschaltet sind.

Wenn Tactility abstürzt, startet es neu und zeigt einen QR-Code an.
Der QR-Code öffnet eine Webseite mit den Details zum Absturz, aber es werden keine Daten an die Entwickler gesendet. Du kannst uns den Absturzbericht aber gerne per E-Mail schicken!
