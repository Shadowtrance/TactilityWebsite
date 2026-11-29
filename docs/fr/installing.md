---
title: "Installation"
description: "Installe Tactility sur ton appareil ESP32 avec l'installateur web ou flashe une release manuellement."
options:
  - title: Installateur web
    text: Installe Tactility directement depuis ton navigateur. Aucun outil nécessaire.
    label: Ouvrir l'installateur web
    url: https://install.tactilityproject.org/?lang=fr
    primary: true
  - title: Releases
    text: Télécharge le firmware de ton appareil et flashe-le toi-même, comme décrit ci-dessous.
    label: Télécharger une release
    url: https://github.com/ByteWelder/Tactility/releases
---

## Flasher manuellement {#manual-flashing}

Après avoir téléchargé une release, assure-toi que [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html) est installé.

Lance le script de flashage :

:::: tabs

::: tab Linux / macOS

Flashe ton périphérique série (souvent `ttyACM0` ou `ttyUSB0`) :

```bash
./flash.sh /dev/ttyACM0
```

Dépannage :

- En cas d'erreur du type 'function: not found', vérifie si ton `bash` est un alias vers un autre shell qui ne prend pas en charge les fonctions (comme dash). Si c'est le cas, fais pointer l'alias vers le vrai bash, ou lance la commande ci-dessus avec le chemin absolu de ton bash (par ex. `/usr/bin/bash ./flash /dev/ttyACM0`).
- En cas d'erreur du type 'No such file or directory [...] stub_flasher_32s3.json', désinstalle esptool et réinstalle-le avec pip/pip3. Certains gestionnaires de paquets (comme apt) [n'ont pas les binaires les plus récents](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168) pour le S3.

:::

::: tab Windows

Flashe en indiquant le port `COM` :

```powershell
flash.ps COM3
```

:::

::::

## Builds de développement {#development-builds}

Si tu es connecté à GitHub, tu y trouveras quelques builds. Ils ne restent toutefois disponibles que quelques jours ou semaines après leur création :
- [Builds du firmware](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [Builds du SDK](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(Les fichiers ZIP se trouvent tout en bas de la page.)
