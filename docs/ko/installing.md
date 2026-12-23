---
title: "설치"
description: "웹 설치 프로그램으로 ESP32 기기에 Tactility를 설치하거나, 릴리스를 직접 플래시하거나, Linux 또는 macOS 컴퓨터에서 실행하세요."
options:
  - title: 웹 설치 프로그램
    text: 브라우저에서 바로 Tactility를 설치하세요. 별도의 도구가 필요 없습니다.
    label: 웹 설치 프로그램 열기
    url: https://install.tactilityproject.org/?lang=ko
    primary: true
  - title: 릴리스
    text: 기기용 펌웨어를 다운로드해서 아래 설명대로 직접 플래시하세요.
    label: 릴리스 다운로드
    url: https://github.com/ByteWelder/Tactility/releases
  - title: 데스크톱
    text: Raspberry Pi나 다른 64비트 Linux 컴퓨터에서 Tactility를 실행하거나, Linux 또는 macOS에서 시뮬레이터로 체험해 보세요.
    label: 데스크톱용 다운로드
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## 직접 플래시하기 {#manual-flashing}

릴리스를 다운로드한 후 [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html)이 설치되어 있는지 확인하세요.

플래시 스크립트를 실행합니다:

:::: tabs

::: tab Linux / macOS

시리얼 장치(보통 `ttyACM0` 또는 `ttyUSB0`)에 플래시합니다:

```bash
./flash.sh /dev/ttyACM0
```

문제 해결:

- 'function: not found' 같은 오류가 나면, `bash`가 함수를 지원하지 않는 다른 셸(예: dash)의 별칭인지 확인하세요. 그렇다면 별칭이 실제 bash를 가리키도록 바꾸거나, 위 명령을 bash의 절대 경로로 실행하세요(예: `/usr/bin/bash ./flash /dev/ttyACM0`).
- 'No such file or directory [...] stub_flasher_32s3.json' 같은 오류가 나면, esptool을 제거한 뒤 pip/pip3로 다시 설치하세요. 일부 패키지 관리자(예: apt)에는 S3용 [최신 바이너리가 없습니다](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168).

:::

::: tab Windows

`COM` 포트를 지정해서 플래시합니다:

```powershell
flash.ps COM3
```

:::

::::

## 데스크톱과 시뮬레이터 {#desktop-and-simulator}

Tactility는 ESP32 기기 없이 컴퓨터에서도 실행됩니다:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): Raspberry Pi(64비트 OS)나 다른 64비트 Linux 컴퓨터에서 Tactility를 창, 전체 화면 또는 화면의 유일한 프로그램으로 실행합니다. 컴퓨터의 Wi-Fi, Bluetooth, 배터리, GPIO를 사용합니다.
- [시뮬레이터](https://docs.tactilityproject.org/main/os-development/simulator/): 가상 하드웨어로 Linux 또는 macOS에서 Tactility와 앱을 체험해 보세요.

다운로드는 해당 페이지(영어)에 있습니다.

## 개발 빌드 {#development-builds}

GitHub에 로그인하면 몇 가지 빌드를 받을 수 있습니다. 단, 빌드 후 며칠에서 몇 주 동안만 받을 수 있습니다:
- [펌웨어 빌드](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [SDK 빌드](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(ZIP 파일은 페이지 맨 아래에 있습니다.)
