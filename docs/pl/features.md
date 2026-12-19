---
title: "Funkcje"
description: "Co oferuje Tactility: aplikacje, App Hub, Wi-Fi, Bluetooth, sieci mesh, tworzenie aplikacji i obsługę sterowników dla urządzeń ESP32."
toc: true
---

Tactility zmienia sprzęt ESP32 w mały komputer z prawdziwym systemem operacyjnym: launcher, aplikacje, ustawienia, zarządzanie plikami i łączność, wszystko gotowe do użycia.
Zainstaluj go prosto z przeglądarki, a potem dodawaj aplikacje z App Hub albo twórz własne.

## Działa na sprzęcie, który kupisz już dziś {#runs-on-hardware-you-can-buy-today}

Od razu obsługiwanych jest ponad 40 urządzeń: od przenośnych urządzeń z klawiaturą, takich jak LilyGO T-Deck, po tablety, takie jak M5Stack Tab5, i różne panele firm Guition i Elecrow.
Pełną listę znajdziesz na stronie [Obsługiwane urządzenia](pl/supported-devices.md).

- **Łatwa instalacja**: wgraj Tactility za pomocą [instalatora webowego](https://install.tactilityproject.org/?lang=pl). Bez instalowania toolchaina.
- **Wiele sposobów sterowania**: działają ekrany dotykowe, klawiatury, trackballe, enkodery obrotowe i zwykłe przyciski.
- **Z interfejsem graficznym lub bez**: korzystaj z pełnego interfejsu albo uruchamiaj urządzenie bez wyświetlacza. Możesz zmienić sposób uruchamiania urządzenia i automatycznie startować potrzebną aplikację.

## Wbudowane aplikacje {#apps-included}

Tactility zawiera aplikacje potrzebne do korzystania z urządzenia i poznawania go:

- **Files**: przeglądanie, tworzenie, kopiowanie i przenoszenie plików i folderów w pamięci wewnętrznej i na karcie SD.
- **Terminal**: pełny terminal zgodny z VT220/xterm, z 256 kolorami, historią przewijania i maksymalnie 4 konsolami wirtualnymi. Wbudowana powłoka obsługuje potoki, skrypty, historię i uzupełnianie klawiszem Tab. Uruchamiaj natywne aplikacje i skrypty powłoki prosto z karty SD, także pełnoekranowe programy jak vi.
- **Mesh**: czatuj na kanałach publicznych i prywatnych albo ze swoimi kontaktami.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** i inne.
- **Settings** do konfiguracji Wi-Fi, Bluetooth, wyglądu urządzenia i wielu innych rzeczy.

## App Hub {#app-hub}

Instaluj kolejne aplikacje prosto z urządzenia za pomocą App Hub. Znajdziesz tam m.in. kalkulator, konsolę szeregową, monitor GPIO, czytnik e-booków, listę zadań oraz gry, takie jak Snake, Breakout i 2048.

## Mówi w twoim języku {#speaks-your-language}

Tactility jest przetłumaczony na wiele języków i obsługuje różne zestawy znaków: od alfabetu łacińskiego ze znakami diakrytycznymi po chiński, japoński i koreański.
Konfiguracja działa w twoim języku już od pierwszego uruchomienia.
Wybierz język podczas konfiguracji lub w ustawieniach, a jego pakiet językowy pobierze się przez Wi-Fi, razem z potrzebną czcionką. Pakiet możesz też zainstalować z karty SD.
Aplikacje mogą też mieć własne tłumaczenia.

## Aktualizacje {#updates}

Tactility sprawdza, czy są nowe wersje, i informuje cię, gdy któraś jest gotowa.
Na obsługiwanych urządzeniach pobiera i instaluje aktualizację przez Wi-Fi, sprawdza pobrany plik i uruchamia się ponownie w nowej wersji.
Na pozostałych urządzeniach instalujesz ją za pomocą [instalatora webowego](https://install.tactilityproject.org/?lang=pl).

## Łączność {#connectivity}

- **Wi-Fi**: połącz się z siecią.
- **Bluetooth**: Bluetooth Low Energy na obsługiwanych urządzeniach.
- **Sieci mesh**: dołącz do sieci [Meshtastic](https://meshtastic.org) i [MeshCore](https://meshcore.co.uk) na urządzeniach z radiem LoRa lub przez ESP-NOW.
- **GPS**: podłącz moduł GPS, aby poznać swoją lokalizację; zegar sam ustawi się według czasu GPS.
- **Czas**: ustaw strefę czasową i miej zawsze dokładny czas dzięki zegarowi sprzętowemu (RTC) lub GPS.
- **Panel webowy**: zarządzaj urządzeniem z przeglądarki. Wysyłaj i pobieraj pliki, instaluj i uruchamiaj aplikacje oraz przeglądaj informacje o systemie.
- **USB**: używaj urządzenia jako pamięci USB, aby kopiować pliki z komputera. Niektóre urządzenia mogą też działać jako host USB dla klawiatur, pamięci masowych i urządzeń MIDI.

## Twórz własne aplikacje {#build-your-own-apps}

- **Aplikacje na karcie SD**: twórz aplikacje graficzne lub terminalowe, skopiuj je na kartę SD i uruchom. Bez przebudowywania firmware'u.
- **Nie tylko aplikacje**: pobierane pakiety aplikacji mogą zawierać moduły sterowników lub usługi działające w tle, dostępne zawsze po uruchomieniu.
- **LVGL lub surowe piksele**: używaj [LVGL](https://lvgl.io) do spójnych interfejsów albo wysyłaj piksele bezpośrednio na wyświetlacz przez sterownik wyświetlacza, aby uzyskać jeszcze szybsze renderowanie.
- **Instalacja przez Wi-Fi**: włącz funkcję „Development” w ustawieniach, aby instalować i uruchamiać aplikacje z komputera przez Wi-Fi. Możesz też przesyłać pliki lub otworzyć zdalny terminal.
- **Symulator na PC**: twórz i testuj na Linuksie, macOS lub Windowsie z WSL, bez wgrywania firmware'u na urządzenie. Symulator ma kilka profili urządzeń, więc możesz zmienić rozmiar ekranu i wygląd launchera.
- Jak zacząć, opisuje [dokumentacja dla deweloperów](https://docs.tactilityproject.org) (po angielsku).

## Sprzęt i sterowniki {#hardware-and-drivers}

Tactility sprawia, że korzystanie z niskopoziomowych protokołów, takich jak I2C, SPI i UART, jest prostsze i bezpieczniejsze.
Sterowniki mają wspólne interfejsy dla wyświetlaczy, dotyku, klawiatur, GPS, dźwięku, zasilania i innych, dzięki czemu aplikacje działają na różnych urządzeniach.
Urządzenia są opisywane za pomocą device trees, co ułatwia dodanie obsługi własnego sprzętu.

## Z poszanowaniem prywatności {#privacy-friendly}

Tactility nie ma telemetrii.
Usługi lokalizacji są opcjonalne: włącz je dla funkcji takich jak automatyczny wybór strefy czasowej albo dla aplikacji, które korzystają z twojej lokalizacji. Możesz wybrać lokalizację przybliżoną (ok. 3 km) lub dokładną.
Aktualizacje, pakiety językowe i aplikacje z App Hub pobierane są z CDN Tactility, który działa na Cloudflare. Poza tym jedyna usługa zewnętrzna, z której korzysta Tactility, to geolokalizacja IP, i to tylko wtedy, gdy usługi lokalizacji są włączone.

Gdy Tactility ulegnie awarii, uruchamia się ponownie i wyświetla kod QR.
Kod QR otwiera stronę ze szczegółami awarii, ale żadne dane nie są wysyłane do twórców. Możesz jednak wysłać nam raport e-mailem!
