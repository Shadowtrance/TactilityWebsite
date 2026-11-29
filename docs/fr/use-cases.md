---
title: "Cas d'utilisation"
description: "À quoi sert Tactility : des outils pour les professionnels sur le terrain, des jeux 3D sur ESP32 et une plateforme pour les makers qui aiment construire et expérimenter."
toc: true
---

Tactility transforme un appareil ESP32 bon marché en ordinateur de poche que tu peux adapter à chaque tâche.
Voici quelques exemples de ce qu'on en fait.

## Professionnels {#professionals}

Pour les techniciens, électriciens, installateurs et spécialistes de la sécurité, un appareil Tactility est une boîte à outils de poche qui va là où un ordinateur portable n'est pas pratique.

- **Outils de terrain** : diagnostique et configure des équipements sur place. L'app **Serial Console** communique par exemple avec des appareils via UART, et l'app **GPIO** affiche l'état actuel de chaque broche.
- **Mesures et capteurs** : lis des capteurs et des modules via I2C, SPI et UART, et sur les appareils compatibles, utilise aussi le GPS, l'audio et plus encore.
- **Sans fil** : travaille avec le Wi-Fi, le Bluetooth LE, ESP-NOW et les réseaux maillés LoRa, même là où il n'y a pas de couverture réseau.
- **Extensible** : ajoute de nouveaux périphériques et pilotes à l'exécution, sans reflasher le firmware.
- **Tes propres outils** : lance tes propres apps et scripts depuis la carte SD et démarre directement sur l'outil dont tu as besoin.
- **Outils modernes** : gère les appareils à distance depuis le navigateur, développe et déploie des apps par Wi-Fi, et teste avec le simulateur sur ton PC.

## Jeux {#gaming}

Les appareils ESP32 en ont plus sous le capot qu'on ne le pense. Tactility donne aux jeux le contrôle total de l'écran et des entrées, avec un accès rapide au pilote d'affichage.

- **Jeux** : joue à des jeux 3D avec le moteur [Jet](https://github.com/cubecoders/jet), ou lance des jeux créés avec Deki.
- **Performances fluides** : DOOM tourne de façon fluide pendant que la connexion Wi-Fi reste active en arrière-plan. Les messages Mesh continuent d'arriver et t'attendent à la fin de la partie.
- **Joue comme tu veux** : avec l'écran tactile, un clavier, un trackball ou des boutons.

## Makers {#makers}

Pour tous ceux qui aiment expérimenter avec le matériel, construire leurs propres appareils ou transformer une idée en projet.

- **Commence avec le matériel que tu as** : Tactility fonctionne sur [de nombreux appareils](fr/supported-devices.md), des consoles portables avec clavier aux tablettes et aux cartes bon marché « Cheap Yellow Display ».
- **Construis ton propre appareil** : les appareils sont décrits avec des device trees. Pour prendre en charge ton propre matériel, il suffit pour l'essentiel de le décrire et d'ajouter les pilotes manquants.
- **Écris des apps sans recompiler le firmware** : mets des apps sur une carte SD ou installe-les depuis ton PC par Wi-Fi. Utilise [LVGL](https://lvgl.io) pour les interfaces ou dessine directement les pixels à l'écran.
- **Expérimente sur ton PC** : le simulateur tourne sous Linux, macOS et Windows (avec WSL), avec des profils pour différentes tailles d'écran.
- **Programme directement sur l'appareil** : compile de petits programmes C directement sur l'appareil, avec les compilateurs **xcc700** et **rcc700** dans le terminal.
- **Branche ce que tu veux** : I2C, SPI et UART sont plus simples et plus sûrs à utiliser, et les pilotes partagent des interfaces communes pour les écrans, le tactile, les claviers, le GPS, l'audio et l'alimentation.
- **Plus que des apps** : les paquets d'apps peuvent contenir des modules de pilotes et des services d'arrière-plan, disponibles après le démarrage.
- **Fais de la musique** : transforme ton appareil en contrôleur MIDI pour n'importe quel DAW ou synthétiseur, ou compose de la chiptune directement sur l'appareil.
- **Découvre comment fonctionne un système d'exploitation** : Tactility est open source, avec un noyau, un modèle de pilotes et des services à explorer.

Lis la [documentation développeur](https://docs.tactilityproject.org) (en anglais) pour te lancer, ou montre à la [communauté](fr/community.md) ce que tu construis.
