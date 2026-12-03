---
title: "Zastosowania"
description: "Do czego ludzie używają Tactility: narzędzia terenowe dla profesjonalistów, gry 3D na ESP32 i platforma dla makerów, którzy lubią budować i eksperymentować."
toc: true
---

Tactility zmienia tanie urządzenie ESP32 w kieszonkowy komputer, który dopasujesz do zadania.
Oto kilka przykładów, jak ludzie go używają.

## Profesjonaliści {#professionals}

Dla techników, elektryków, instalatorów i specjalistów od bezpieczeństwa urządzenie z Tactility to kieszonkowy zestaw narzędzi, który sprawdza się tam, gdzie laptop jest niewygodny.

- **Narzędzia terenowe**: diagnozuj i konfiguruj sprzęt na miejscu. Na przykład aplikacja **Serial Console** komunikuje się z urządzeniami przez UART, a aplikacja **GPIO** pokazuje bieżący stan każdego pinu.
- **Pomiary i czujniki**: odczytuj czujniki i moduły przez I2C, SPI i UART, a na obsługiwanych urządzeniach korzystaj też z GPS, dźwięku i innych.
- **Łączność bezprzewodowa**: pracuj z Wi-Fi, Bluetooth LE, ESP-NOW i sieciami mesh LoRa, nawet tam, gdzie nie ma zasięgu.
- **Rozszerzalność**: dodawaj nowe peryferia i sterowniki w trakcie działania, bez ponownego wgrywania firmware'u.
- **Własne narzędzia**: uruchamiaj własne aplikacje i skrypty z karty SD i startuj od razu w potrzebnym narzędziu.
- **Nowoczesne narzędzia**: zarządzaj urządzeniami zdalnie z przeglądarki, twórz i wdrażaj aplikacje przez Wi-Fi i testuj je w symulatorze na komputerze.

## Gry {#gaming}

Urządzenia ESP32 potrafią więcej, niż się wydaje. Tactility daje grom pełną kontrolę nad ekranem i sterowaniem oraz szybki dostęp do sterownika wyświetlacza.

- **Gry**: graj w gry 3D na silniku [Jet](https://github.com/cubecoders/jet) albo uruchamiaj gry stworzone w Deki.
- **Płynne działanie**: DOOM działa płynnie, a Wi-Fi pozostaje połączone w tle. Wiadomości Mesh wciąż przychodzą i czekają na ciebie po zakończeniu gry.
- **Graj po swojemu**: na ekranie dotykowym, klawiaturze, trackballu lub przyciskach.

## Makerzy {#makers}

Dla osób, które lubią eksperymentować ze sprzętem, budować własne urządzenia albo zmieniać pomysły w projekty.

- **Zacznij od sprzętu, który masz**: Tactility działa na [wielu urządzeniach](pl/supported-devices.md), od przenośnych urządzeń z klawiaturą po tablety i tanie płytki „Cheap Yellow Display”.
- **Zbuduj własne urządzenie**: urządzenia są opisywane za pomocą device trees, więc dodanie obsługi własnego sprzętu sprowadza się głównie do jego opisania i dodania brakujących sterowników.
- **Pisz aplikacje bez przebudowywania firmware'u**: umieść aplikacje na karcie SD lub zainstaluj je z komputera przez Wi-Fi. Używaj [LVGL](https://lvgl.io) do interfejsów albo rysuj piksele bezpośrednio na wyświetlaczu.
- **Eksperymentuj na komputerze**: symulator działa na Linuksie, macOS i Windowsie (z WSL), z profilami dla różnych rozmiarów ekranu.
- **Programuj na samym urządzeniu**: kompiluj małe programy w C bezpośrednio na urządzeniu za pomocą kompilatorów **xcc700** i **rcc700** w Terminalu.
- **Podłącz cokolwiek**: I2C, SPI i UART są prostsze i bezpieczniejsze w użyciu, a sterowniki mają wspólne interfejsy dla wyświetlaczy, dotyku, klawiatur, GPS, dźwięku i zasilania.
- **Więcej niż aplikacje**: pakiety aplikacji mogą zawierać moduły sterowników i usługi działające w tle, dostępne po uruchomieniu.
- **Twórz muzykę**: zmień urządzenie w kontroler MIDI dla dowolnego DAW lub syntezatora albo komponuj chiptune bezpośrednio na urządzeniu.
- **Poznaj działanie systemu operacyjnego**: Tactility jest open source, z jądrem, modelem sterowników i usługami, które możesz zgłębiać.

Zajrzyj do [dokumentacji dla deweloperów](https://docs.tactilityproject.org) (po angielsku), aby zacząć, albo pokaż [społeczności](pl/community.md), co budujesz.
