---
title: "Instalação"
description: "Instale o Tactility no seu dispositivo ESP32 com o instalador web, grave uma versão manualmente ou execute-o num computador Linux ou macOS."
options:
  - title: Instalador web
    text: Instale o Tactility diretamente a partir do browser. Não precisa de ferramentas.
    label: Abrir o instalador web
    url: https://install.tactilityproject.org/?lang=pt
    primary: true
  - title: Versões
    text: Transfira o firmware para o seu dispositivo e grave-o você mesmo, como descrito abaixo.
    label: Transferir uma versão
    url: https://github.com/ByteWelder/Tactility/releases
  - title: Computador
    text: Execute o Tactility num Raspberry Pi ou noutro computador Linux de 64 bits, ou experimente-o com o simulador em Linux ou macOS.
    label: Transferir para computador
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## Gravação manual {#manual-flashing}

Depois de transferir uma versão, certifique-se de que tem o [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html) instalado.

Execute o script de gravação:

:::: tabs

::: tab Linux / macOS

Grave o firmware no seu dispositivo série (normalmente `ttyACM0` ou `ttyUSB0`):

```bash
./flash.sh /dev/ttyACM0
```

Resolução de problemas:

- Se obtiver um erro como 'function: not found', verifique se o seu `bash` é um alias para outra shell sem suporte para funções (como o dash). Se for o caso, aponte o alias para o bash verdadeiro ou execute o comando acima com o caminho absoluto do seu bash (por exemplo, `/usr/bin/bash ./flash /dev/ttyACM0`).
- Se obtiver um erro como 'No such file or directory [...] stub_flasher_32s3.json', desinstale o esptool e volte a instalá-lo com pip/pip3. Alguns gestores de pacotes (como o apt) [não têm os binários mais recentes](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168) para o S3.

:::

::: tab Windows

Grave indicando a porta `COM`:

```powershell
flash.ps COM3
```

:::

::::

## Computador e simulador {#desktop-and-simulator}

O Tactility também funciona em computadores, sem um dispositivo ESP32:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): o Tactility num Raspberry Pi (sistema de 64 bits) ou noutro computador Linux de 64 bits, numa janela, em ecrã inteiro ou como único programa no ecrã. Usa o Wi-Fi, o Bluetooth, a bateria e os GPIO do computador.
- [Simulador](https://docs.tactilityproject.org/main/os-development/simulator/): experimente o Tactility e as suas apps em Linux ou macOS, com hardware simulado.

As transferências estão nessas páginas (em inglês).

## Versões de desenvolvimento {#development-builds}

Se tiver sessão iniciada no GitHub, encontra lá algumas versões de desenvolvimento, mas só ficam disponíveis durante alguns dias ou semanas depois de serem criadas:
- [Versões do firmware](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [Versões do SDK](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(Os ficheiros ZIP estão no fundo da página.)
