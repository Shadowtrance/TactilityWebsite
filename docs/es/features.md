---
title: "Funciones"
description: "Lo que ofrece Tactility: apps, App Hub, Wi-Fi, Bluetooth, redes mesh, desarrollo de apps y soporte de drivers para dispositivos ESP32."
toc: true
---

Tactility convierte el hardware ESP32 en un pequeño ordenador con un sistema operativo de verdad: lanzador, apps, ajustes, gestión de archivos y conectividad, todo listo para usar.
Instálalo desde el navegador y añade apps desde la App Hub o crea las tuyas.

## Funciona en hardware que puedes comprar hoy {#runs-on-hardware-you-can-buy-today}

Más de 40 dispositivos son compatibles de serie: desde dispositivos de mano con teclado como el LilyGO T-Deck hasta tablets como la M5Stack Tab5 y diversos paneles de Guition y Elecrow.
Consulta la lista completa en [Dispositivos compatibles](es/supported-devices.md).

- **Fácil de instalar**: flashea Tactility con el [instalador web](https://install.tactilityproject.org/?lang=es). No necesitas toolchain.
- **Muchos tipos de entrada**: funcionan pantallas táctiles, teclados, trackballs, encoders rotativos y botones simples.
- **Con interfaz gráfica o sin pantalla**: usa la interfaz completa o funciona sin pantalla. Puedes cambiar cómo arranca el dispositivo e iniciar automáticamente la app que necesites.

## Apps incluidas {#apps-included}

Tactility incluye las apps que necesitas para usar y explorar tu dispositivo:

- **Files**: explora, crea, copia y mueve archivos y carpetas en el almacenamiento interno y en la tarjeta SD.
- **Terminal**: un terminal completo compatible con VT220/xterm, con 256 colores, historial de desplazamiento y hasta 4 consolas virtuales. Su shell integrada tiene tuberías, scripts, historial y autocompletado con Tab. Ejecuta apps nativas y scripts de shell directamente desde la tarjeta SD, incluso apps a pantalla completa como vi.
- **Mesh**: chatea en canales públicos o privados, o con tus contactos.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** y más.
- **Settings** para Wi-Fi, Bluetooth, la apariencia del dispositivo y mucho más.

## App Hub {#app-hub}

Instala más apps directamente desde el dispositivo con la App Hub. Por ejemplo: una calculadora, una consola serie, un monitor GPIO, un lector de libros electrónicos, una lista de tareas y juegos como Snake, Breakout y 2048.

## Habla tu idioma {#speaks-your-language}

Tactility está traducido a muchos idiomas y admite varios juegos de caracteres: desde el alfabeto latino con acentos hasta el chino, el japonés y el coreano.
La configuración inicial aparece en tu idioma desde el primer arranque.
Elige un idioma durante la configuración o en los ajustes, y su paquete de idioma se descarga por Wi-Fi, incluida la fuente que necesite. También puedes instalar un paquete desde una tarjeta SD.
Las apps también pueden incluir sus propias traducciones.

## Actualizaciones {#updates}

Tactility busca nuevas versiones y te avisa cuando hay una lista.
En los dispositivos compatibles, descarga e instala la actualización por Wi-Fi, comprueba la descarga y se reinicia con la nueva versión.
En otros dispositivos, la instalas con el [instalador web](https://install.tactilityproject.org/?lang=es).

## Conectividad {#connectivity}

- **Wi-Fi**: conéctate a una red.
- **Bluetooth**: Bluetooth Low Energy en los dispositivos compatibles.
- **Redes mesh**: únete a redes [Meshtastic](https://meshtastic.org) y [MeshCore](https://meshcore.co.uk) en dispositivos con radio LoRa o mediante ESP-NOW.
- **GPS**: conecta un módulo GPS para obtener tu ubicación; el reloj se ajusta solo con la hora del GPS.
- **Hora**: configura la zona horaria y mantén la hora correcta con un reloj de hardware (RTC) o el GPS.
- **Panel web**: gestiona tu dispositivo desde un navegador. Sube y descarga archivos, instala y ejecuta apps y consulta la información del sistema.
- **USB**: usa el dispositivo como unidad USB para copiar archivos desde tu ordenador. Algunos dispositivos también pueden funcionar como host USB para teclados, almacenamiento y dispositivos MIDI.

## Crea tus propias apps {#build-your-own-apps}

- **Apps en una tarjeta SD**: crea apps gráficas o de terminal, cópialas a una tarjeta SD y ejecútalas. No hace falta recompilar el firmware.
- **No solo apps**: los paquetes de apps descargables pueden contener módulos de drivers o servicios en segundo plano que están siempre disponibles tras el arranque.
- **LVGL o píxeles directos**: usa [LVGL](https://lvgl.io) para interfaces de usuario coherentes, o envía píxeles directamente a la pantalla con el driver de pantalla para un renderizado aún más rápido.
- **Instalación por Wi-Fi**: activa la función «Development» en los ajustes para instalar y ejecutar apps desde tu PC por Wi-Fi. También puedes transferir archivos o abrir un terminal remoto.
- **Simulador para PC**: desarrolla y prueba en Linux, macOS o Windows con WSL, sin flashear ningún dispositivo. El simulador tiene varios perfiles de dispositivo, así que puedes cambiar el tamaño de pantalla y el aspecto del lanzador.
- Consulta la [documentación para desarrolladores](https://docs.tactilityproject.org) (en inglés) para empezar.

## Hardware y drivers {#hardware-and-drivers}

Tactility hace que usar protocolos de bajo nivel como I2C, SPI y UART sea más fácil y seguro.
Los drivers comparten interfaces comunes para pantallas, táctil, teclados, GPS, audio, alimentación y más, de modo que las apps funcionan en distintos dispositivos.
Los dispositivos se describen con device trees, lo que facilita añadir soporte para tu propio hardware.

## Respeta tu privacidad {#privacy-friendly}

Tactility no tiene telemetría.
Los servicios de ubicación son opcionales: actívalos para funciones como la selección automática de la zona horaria o para apps que usan tu ubicación. Puedes elegir entre ubicación aproximada (unos 3 km) o precisa.
Las actualizaciones, los paquetes de idioma y las apps de App Hub se descargan desde la CDN de Tactility, que funciona sobre Cloudflare. Aparte de eso, el único servicio de terceros que usa Tactility es la geolocalización por IP, y solo mientras los servicios de ubicación están activados.

Cuando Tactility falla, se reinicia y muestra un código QR.
El código QR abre una página web con los detalles del fallo, pero no se envía ningún dato a los desarrolladores. ¡Aunque puedes enviarnos el informe por correo si quieres!
