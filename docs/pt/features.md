---
title: "Funcionalidades"
description: "O que o Tactility oferece: apps, App Hub, Wi-Fi, Bluetooth, redes mesh, desenvolvimento de apps e suporte de drivers para dispositivos ESP32."
toc: true
---

O Tactility transforma hardware ESP32 num pequeno computador com um verdadeiro sistema operativo: launcher, apps, definições, gestão de ficheiros e conectividade, tudo pronto a usar.
Instale-o diretamente a partir do browser e depois adicione apps a partir do App Hub ou crie as suas.

## Funciona em hardware que pode comprar hoje {#runs-on-hardware-you-can-buy-today}

Mais de 50 dispositivos são suportados de origem, desde portáteis com teclado como o LilyGO T-Deck e o M5Stack Cardputer a tablets como o M5Stack Tab5 e placas económicas "Cheap Yellow Display".
Consulte a lista completa em [Dispositivos suportados](pt/supported-devices.md).

- **Fácil de instalar**: instale o Tactility com o [instalador web](https://install.tactilityproject.org/?lang=pt). Não precisa de toolchain.
- **Muitos tipos de entrada**: ecrãs táteis, teclados, trackballs, encoders rotativos e simples botões funcionam todos.
- **Com interface gráfica ou headless**: use a interface completa ou execute sem ecrã. Pode alterar a forma como o dispositivo arranca e iniciar automaticamente a app de que precisa.

## Apps incluídas {#apps-included}

O Tactility inclui as apps de que precisa para usar e explorar o seu dispositivo:

- **Files**: navegar, criar, copiar e mover ficheiros e pastas no armazenamento interno e no cartão SD.
- **Terminal**: uma linha de comandos no próprio dispositivo. Execute apps nativas e scripts de shell diretamente a partir do cartão SD.
- **Mesh**: converse em canais públicos ou privados, ou com os seus contactos.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** e muito mais.
- **Settings** para Wi-Fi, Bluetooth, aspeto do dispositivo e muito mais.

## App Hub {#app-hub}

Instale mais apps diretamente no dispositivo com o App Hub. Por exemplo, uma calculadora, uma consola série, um monitor GPIO, um leitor de e-books, uma lista de tarefas e jogos como Snake, Breakout e 2048.

## Conectividade {#connectivity}

- **Wi-Fi**: ligue-se a uma rede.
- **Bluetooth**: Bluetooth Low Energy nos dispositivos suportados.
- **Redes mesh**: junte-se a redes [Meshtastic](https://meshtastic.org) e [MeshCore](https://meshcore.co.uk) em dispositivos com rádio LoRa ou através de ESP-NOW.
- **Painel web**: gira o seu dispositivo a partir do browser. Envie e transfira ficheiros, instale e execute apps e consulte informações do sistema.
- **USB**: use o dispositivo como pen USB para copiar ficheiros a partir do computador. Alguns dispositivos também podem funcionar como anfitrião USB para teclados, armazenamento e dispositivos MIDI.

## Crie as suas próprias apps {#build-your-own-apps}

- **Apps num cartão SD**: crie apps gráficas ou de terminal, coloque-as num cartão SD e execute-as. Sem recompilar o firmware.
- **Não só apps**: os pacotes de apps transferíveis podem conter módulos de drivers ou serviços em segundo plano, sempre disponíveis após o arranque.
- **LVGL ou píxeis em bruto**: use [LVGL](https://lvgl.io) para interfaces consistentes ou envie píxeis diretamente para o ecrã com o driver de ecrã, para uma renderização ainda mais rápida.
- **Instalação por Wi-Fi**: ative a funcionalidade "Development" nas definições para instalar e executar apps a partir do seu computador por Wi-Fi. Também pode transferir ficheiros ou abrir um terminal remoto.
- **Simulador no computador**: desenvolva e teste em Linux, macOS ou Windows com WSL, sem instalar nada num dispositivo. O simulador tem vários perfis de dispositivo, para alterar o tamanho do ecrã e o aspeto do launcher.
- Consulte a [documentação para programadores](https://docs.tactilityproject.org) (em inglês) para começar.

## Hardware e drivers {#hardware-and-drivers}

O Tactility torna mais fácil e seguro usar protocolos de baixo nível como I2C, SPI e UART.
Os drivers partilham interfaces comuns para ecrãs, toque, teclados, GPS, áudio, energia e muito mais, para que as apps funcionem em vários dispositivos.
Os dispositivos são descritos com device trees, o que facilita adicionar suporte para o seu próprio hardware.

## Relatórios de falhas que respeitam a privacidade {#privacy-friendly-crash-reporting}

Quando o Tactility falha, reinicia e mostra um código QR.
O código QR abre uma página web com os detalhes da falha, mas nenhum dado é enviado aos programadores. No entanto, pode enviar-nos o relatório por e-mail!
