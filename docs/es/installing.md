---
title: "Instalación"
description: "Instala Tactility en tu dispositivo ESP32 con el instalador web, flashea una versión manualmente o ejecútalo en un ordenador con Linux o macOS."
options:
  - title: Instalador web
    text: Instala Tactility directamente desde tu navegador. No necesitas herramientas.
    label: Abrir el instalador web
    url: https://install.tactilityproject.org/?lang=es
    primary: true
  - title: Versiones
    text: Descarga el firmware para tu dispositivo y flashéalo tú mismo, como se describe abajo.
    label: Descargar una versión
    url: https://github.com/ByteWelder/Tactility/releases
  - title: Escritorio
    text: Ejecuta Tactility en una Raspberry Pi u otro ordenador Linux de 64 bits, o pruébalo con el simulador en Linux o macOS.
    label: Descargar para escritorio
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## Flasheo manual {#manual-flashing}

Después de descargar una versión, asegúrate de tener instalado [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html).

Ejecuta el script de flasheo:

:::: tabs

::: tab Linux / macOS

Flashea tu dispositivo serie (normalmente `ttyACM0` o `ttyUSB0`):

```bash
./flash.sh /dev/ttyACM0
```

Solución de problemas:

- Si obtienes un error como 'function: not found', comprueba si tu `bash` es un alias de otra shell sin soporte para funciones (como dash). Si es así, cambia el alias para que apunte al bash real, o ejecuta el comando anterior con la ruta absoluta a tu bash (p. ej. `/usr/bin/bash ./flash /dev/ttyACM0`).
- Si obtienes un error como 'No such file or directory [...] stub_flasher_32s3.json', desinstala esptool y vuelve a instalarlo con pip/pip3. Algunos gestores de paquetes (como apt) [no tienen los binarios más recientes](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168) para el S3.

:::

::: tab Windows

Flashea indicando el puerto `COM`:

```powershell
flash.ps COM3
```

:::

::::

## Escritorio y simulador {#desktop-and-simulator}

Tactility también funciona en ordenadores, sin un dispositivo ESP32:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): Tactility en una Raspberry Pi (sistema operativo de 64 bits) u otro ordenador Linux de 64 bits, en una ventana, a pantalla completa o como único programa en pantalla. Usa el Wi-Fi, el Bluetooth, la batería y los GPIO del ordenador.
- [Simulador](https://docs.tactilityproject.org/main/os-development/simulator/): prueba Tactility y sus apps en Linux o macOS, con hardware simulado.

Las descargas están en esas páginas (en inglés).

## Versiones de desarrollo {#development-builds}

Si has iniciado sesión en GitHub, allí encontrarás algunas compilaciones, pero solo están disponibles unos días o semanas después de crearse:
- [Compilaciones del firmware](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [Compilaciones del SDK](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(Los archivos zip están al final de la página).
