# Borne v1

Le système doit fonctionner sur Raspberry Pi B, proposer un menu avec différents émulateurs qui doivent êtres préalablement configurés avec les touches définies : W,X,C,V,B,N, haut/bas/gauche/droite.

  * La touche Échap permet de quitter l'émulateur et de revenir sur le menu principal ;
  * La touche X permet le choix d'un émulateur ;
  * La touche F1 permet de mettre en pause et de revenir au menu de Lakka.

La distribution choisie, doit inclure le programme [« Retrogame »]([https://github.com/DockerSpace/Adafruit-Retrogame), modifié et compilé pour prendre en charge les boutons de notre panel. Ce programme sera installé en « daemon » pour fonctionner en tâche de fond.

Un thème personnalisé pourrait être réalisé en reprenant le thème du blog.

## Interrogations
  * Que faire pour les consoles à plus de 6 boutons ?

## Distributions Raspberry Pi
### Lakka.tv

Site : [Lakka](http://www.lakka.tv)

Distribution basée sur OpenELEC et RetroArch, menu design et épuré dans sa dernière version, touches : X pour valider, W (Z en Qwerty) pour retour, Échap pour quitter l'émulateur.

Émulateurs testés : GBC, NES, SNES, Master System, Neo Geo.

Compilation et intégration de retrogame : OK.

Manette XBox 360 fonctionnelle.

### À tester
  * [PiPlay](http://pimame.org/) (anciennement PiMAME)
  * [RetroPie]([http://blog.petrockblock.com/retropie/)
  * [ChameleonPi](http://chameleon.enging.com)