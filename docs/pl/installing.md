---
title: "Instalacja"
description: "Zainstaluj Tactility na urządzeniu ESP32 za pomocą instalatora webowego, wgraj wydanie ręcznie albo uruchom system na komputerze z Linuksem lub macOS."
options:
  - title: Instalator webowy
    text: Zainstaluj Tactility prosto z przeglądarki. Bez dodatkowych narzędzi.
    label: Otwórz instalator webowy
    url: https://install.tactilityproject.org/?lang=pl
    primary: true
  - title: Wydania
    text: Pobierz firmware dla swojego urządzenia i wgraj go samodzielnie, jak opisano poniżej.
    label: Pobierz wydanie
    url: https://github.com/ByteWelder/Tactility/releases
  - title: Komputer
    text: Uruchom Tactility na Raspberry Pi lub innym 64-bitowym komputerze z Linuksem albo wypróbuj go w symulatorze na Linuksie lub macOS.
    label: Pobierz na komputer
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## Ręczne wgrywanie {#manual-flashing}

Po pobraniu wydania upewnij się, że masz zainstalowane [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html).

Uruchom skrypt wgrywania:

:::: tabs

::: tab Linux / macOS

Wgraj firmware na swoje urządzenie szeregowe (często `ttyACM0` lub `ttyUSB0`):

```bash
./flash.sh /dev/ttyACM0
```

Rozwiązywanie problemów:

- Jeśli pojawi się błąd typu 'function: not found', sprawdź, czy `bash` nie jest aliasem innej powłoki bez obsługi funkcji (np. dash). Jeśli tak, wskaż w aliasie prawdziwego basha albo uruchom powyższe polecenie z pełną ścieżką do basha (np. `/usr/bin/bash ./flash /dev/ttyACM0`).
- Jeśli pojawi się błąd typu 'No such file or directory [...] stub_flasher_32s3.json', odinstaluj esptool i zainstaluj go ponownie przez pip/pip3. Niektóre menedżery pakietów (np. apt) [nie mają najnowszych plików binarnych](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168) dla S3.

:::

::: tab Windows

Wgraj firmware, podając port `COM`:

```powershell
flash.ps COM3
```

:::

::::

## Komputer i symulator {#desktop-and-simulator}

Tactility działa też na komputerach, bez urządzenia ESP32:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): Tactility na Raspberry Pi (64-bitowy system) lub innym 64-bitowym komputerze z Linuksem, w oknie, na pełnym ekranie albo jako jedyny program na ekranie. Korzysta z Wi-Fi, Bluetootha, baterii i GPIO komputera.
- [Symulator](https://docs.tactilityproject.org/main/os-development/simulator/): wypróbuj Tactility i jego aplikacje na Linuksie lub macOS, z emulowanym sprzętem.

Pliki do pobrania znajdziesz na tych stronach (po angielsku).

## Wersje deweloperskie {#development-builds}

Jeśli jesteś zalogowany na GitHubie, znajdziesz tam kilka wersji deweloperskich. Są one jednak dostępne tylko przez kilka dni lub tygodni od zbudowania:
- [Wersje firmware'u](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [Wersje SDK](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(Pliki ZIP znajdziesz na samym dole strony.)
