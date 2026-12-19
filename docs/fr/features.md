---
title: "Fonctionnalités"
description: "Ce que Tactility propose : apps, App Hub, Wi-Fi, Bluetooth, réseaux maillés, développement d'apps et prise en charge des pilotes pour les appareils ESP32."
toc: true
---

Tactility transforme du matériel ESP32 en petit ordinateur doté d'un vrai système d'exploitation : lanceur, apps, paramètres, gestion des fichiers et connectivité, le tout prêt à l'emploi.
Installe-le directement depuis ton navigateur, puis ajoute des apps depuis l'App Hub ou développe les tiennes.

## Fonctionne sur du matériel disponible aujourd'hui {#runs-on-hardware-you-can-buy-today}

Plus de 40 appareils sont pris en charge d'office : des consoles portables avec clavier comme le LilyGO T-Deck aux tablettes comme le M5Stack Tab5 et divers écrans de Guition et Elecrow.
La liste complète se trouve sur la page [Appareils pris en charge](fr/supported-devices.md).

- **Installation facile** : flashe Tactility avec l'[installateur web](https://install.tactilityproject.org/?lang=fr). Aucune toolchain nécessaire.
- **De nombreux modes de saisie** : écrans tactiles, claviers, trackballs, encodeurs rotatifs et simples boutons fonctionnent.
- **Avec interface ou headless** : utilise l'interface complète ou fais tourner l'appareil sans écran. Tu peux choisir comment l'appareil démarre et lancer automatiquement l'app dont tu as besoin.

## Apps incluses {#apps-included}

Tactility est fourni avec les apps dont tu as besoin pour utiliser et explorer ton appareil :

- **Files** : parcourir, créer, copier et déplacer des fichiers et des dossiers dans la mémoire interne et sur la carte SD.
- **Terminal** : un terminal complet compatible VT220/xterm, avec 256 couleurs, un historique de défilement et jusqu'à 4 consoles virtuelles. Son shell intégré gère les pipes, les scripts, l'historique et la complétion avec Tab. Lance des apps natives et des scripts shell directement depuis la carte SD, y compris des apps plein écran comme vi.
- **Mesh** : discute dans des canaux publics ou privés, ou avec tes contacts.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** et plus encore.
- **Settings** pour le Wi-Fi, le Bluetooth, l'apparence de l'appareil et bien plus.

## App Hub {#app-hub}

Installe d'autres apps directement sur l'appareil via l'App Hub. On y trouve par exemple une calculatrice, une console série, un moniteur GPIO, une liseuse d'e-books, une liste de tâches et des jeux comme Snake, Breakout et 2048.

## Parle ta langue {#speaks-your-language}

Tactility est traduit dans de nombreuses langues et prend en charge divers jeux de caractères : de l'alphabet latin accentué au chinois, au japonais et au coréen.
La configuration s'affiche dans ta langue dès le premier démarrage.
Choisis une langue pendant la configuration ou dans les réglages, et son pack de langue se télécharge en Wi-Fi, avec la police nécessaire. Tu peux aussi installer un pack depuis une carte SD.
Les apps peuvent aussi fournir leurs propres traductions.

## Mises à jour {#updates}

Tactility recherche les nouvelles versions et te prévient quand l'une d'elles est prête.
Sur les appareils compatibles, il télécharge et installe la mise à jour en Wi-Fi, vérifie le téléchargement et redémarre sur la nouvelle version.
Sur les autres appareils, tu l'installes avec l'[installateur web](https://install.tactilityproject.org/?lang=fr).

## Connectivité {#connectivity}

- **Wi-Fi** : connecte-toi à un réseau.
- **Bluetooth** : Bluetooth Low Energy sur les appareils compatibles.
- **Réseaux maillés** : rejoins les réseaux [Meshtastic](https://meshtastic.org) et [MeshCore](https://meshcore.co.uk), sur les appareils équipés d'une radio LoRa ou via ESP-NOW.
- **GPS** : branche un module GPS pour obtenir ta position ; l'horloge se règle toute seule sur l'heure GPS.
- **Heure** : choisis le fuseau horaire et garde l'heure exacte grâce à une horloge matérielle (RTC) ou au GPS.
- **Tableau de bord web** : gère ton appareil depuis le navigateur. Envoie et télécharge des fichiers, installe et lance des apps et consulte les informations système.
- **USB** : utilise l'appareil comme clé USB pour copier des fichiers depuis ton ordinateur. Certains appareils peuvent aussi servir d'hôte USB pour des claviers, du stockage et des appareils MIDI.

## Développe tes propres apps {#build-your-own-apps}

- **Apps sur carte SD** : développe des apps graphiques ou en mode terminal, copie-les sur une carte SD et lance-les. Inutile de recompiler le firmware.
- **Pas seulement des apps** : les paquets d'apps téléchargeables peuvent contenir des modules de pilotes ou des services d'arrière-plan, toujours disponibles après le démarrage.
- **LVGL ou pixels bruts** : utilise [LVGL](https://lvgl.io) pour des interfaces cohérentes, ou écris directement les pixels à l'écran via le pilote d'affichage pour un rendu encore plus rapide.
- **Installation par Wi-Fi** : active la fonction « Development » dans les paramètres pour installer et lancer des apps depuis ton PC par Wi-Fi. Tu peux aussi transférer des fichiers ou ouvrir un terminal distant.
- **Simulateur sur PC** : développe et teste sous Linux, macOS ou Windows avec WSL, sans flasher d'appareil. Le simulateur propose plusieurs profils d'appareil, pour changer la taille de l'écran et l'apparence du lanceur.
- La [documentation développeur](https://docs.tactilityproject.org) (en anglais) explique comment démarrer.

## Matériel et pilotes {#hardware-and-drivers}

Tactility rend l'utilisation des protocoles bas niveau comme I2C, SPI et UART plus simple et plus sûre.
Les pilotes partagent des interfaces communes pour les écrans, le tactile, les claviers, le GPS, l'audio, l'alimentation et plus encore, pour que les apps fonctionnent sur différents appareils.
Les appareils sont décrits avec des device trees, ce qui facilite la prise en charge de ton propre matériel.

## Respectueux de la vie privée {#privacy-friendly}

Tactility n'a pas de télémétrie.
Les services de localisation sont facultatifs : active-les pour des fonctions comme le choix automatique du fuseau horaire, ou pour les apps qui utilisent ta position. Tu choisis entre une position approximative (environ 3 km) et précise.
Les mises à jour, les packs de langue et les apps de l'App Hub se téléchargent depuis le CDN de Tactility, qui fonctionne sur Cloudflare. À part ça, le seul service tiers utilisé par Tactility est la géolocalisation par IP, et uniquement quand les services de localisation sont activés.

Quand Tactility plante, il redémarre et affiche un QR code.
Ce QR code ouvre une page web avec les détails du plantage, mais aucune donnée n'est envoyée aux développeurs. N'hésite pas à nous envoyer le rapport de plantage par e-mail !
