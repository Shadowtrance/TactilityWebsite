---
title: "Casos de utilização"
description: "Para que se usa o Tactility: ferramentas de campo para profissionais, jogos 3D em ESP32 e uma plataforma para makers que gostam de construir e experimentar."
toc: true
---

O Tactility transforma um dispositivo ESP32 económico num computador de bolso que pode adaptar a cada tarefa.
Eis algumas das formas como é usado.

## Profissionais {#professionals}

Para técnicos, eletricistas, instaladores e profissionais de segurança, um dispositivo Tactility é uma caixa de ferramentas de bolso que chega onde um portátil não é prático.

- **Ferramentas de campo**: diagnostique e configure equipamentos no local. Por exemplo, a app **Serial Console** comunica com dispositivos através de UART e a app **GPIO** mostra o estado de cada pino em tempo real.
- **Medições e sensores**: leia sensores e módulos através de I2C, SPI e UART, com GPS, áudio e muito mais nos dispositivos suportados.
- **Sem fios**: trabalhe com Wi-Fi, Bluetooth LE, ESP-NOW e redes mesh LoRa, mesmo onde não há cobertura de rede.
- **Extensível**: adicione novos periféricos e drivers em tempo de execução, sem voltar a gravar o firmware.
- **Ferramentas próprias**: execute as suas próprias apps e scripts a partir do cartão SD e arranque diretamente na ferramenta de que precisa.
- **Ferramentas modernas**: gira dispositivos remotamente a partir do browser, desenvolva e instale apps por Wi-Fi e teste no seu computador com o simulador.

## Jogos {#gaming}

Os dispositivos ESP32 são mais capazes do que parecem. O Tactility dá aos jogos controlo total do ecrã e da entrada, com acesso rápido ao driver de ecrã.

- **Jogos**: jogue jogos 3D com o motor [Jet](https://github.com/cubecoders/jet) ou execute jogos criados com o Deki.
- **Desempenho fluido**: o DOOM corre de forma fluida enquanto o Wi-Fi se mantém ligado em segundo plano. As mensagens Mesh continuam a chegar, prontas a ler quando o jogo acabar.
- **Jogue à sua maneira**: com ecrã tátil, teclado, trackball ou botões.

## Makers {#makers}

Para quem gosta de experimentar com hardware, construir os seus próprios dispositivos ou transformar uma ideia num projeto.

- **Comece com o hardware que tem**: o Tactility funciona em [muitos dispositivos](pt/supported-devices.md), desde portáteis com teclado a tablets e placas económicas "Cheap Yellow Display".
- **Construa o seu próprio dispositivo**: os dispositivos são descritos com device trees, por isso adicionar suporte para o seu hardware resume-se sobretudo a descrevê-lo e a adicionar os drivers em falta.
- **Escreva apps sem recompilar o firmware**: coloque apps num cartão SD ou instale-as a partir do computador por Wi-Fi. Use [LVGL](https://lvgl.io) para interfaces ou desenhe píxeis diretamente no ecrã.
- **Experimente no computador**: o simulador funciona em Linux, macOS e Windows (com WSL), com perfis para diferentes tamanhos de ecrã.
- **Programe no próprio dispositivo**: compile pequenos programas em C diretamente no dispositivo com os compiladores **xcc700** e **rcc700** no Terminal.
- **Ligue o que quiser**: I2C, SPI e UART são mais fáceis e seguros de usar, e os drivers partilham interfaces comuns para ecrãs, toque, teclados, GPS, áudio e energia.
- **Mais do que apps**: os pacotes de apps podem incluir módulos de drivers e serviços em segundo plano, disponíveis após o arranque.
- **Faça música**: transforme o seu dispositivo num controlador MIDI para qualquer DAW ou sintetizador, ou componha chiptunes diretamente no dispositivo.
- **Aprenda como funciona um sistema operativo**: o Tactility é open source, com um kernel, um modelo de drivers e serviços que pode explorar.

Consulte a [documentação para programadores](https://docs.tactilityproject.org) (em inglês) para começar, ou partilhe o que está a construir com a [comunidade](pt/community.md).
