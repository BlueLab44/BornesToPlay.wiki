# Utiliser la découpeuse laser

Vous aurez besoin :
  * Du logiciel [Inkscape](http://www.inkscape.org/fr/telechargement/)
  * Du logiciel [LaserCut](https://wiki.nottinghack.org.uk/wiki/Laser_cutter/LaserCut/Install)
  * D'une découpeuse laser
  * De plaque medium

Étapes :
  - Tout d'abord, on réalise le patron avec Inkscape et on veille à ce que le plan soit en millimètres : ![inkscape_01](https://user-images.githubusercontent.com/119288/53772949-9e427100-3ee8-11e9-8a90-d46229c0c64f.png)
  - Une fois le patron terminé, on s'assure que les formes n'aient pas de fond et que les contours aient une épaisseur de 0,001 mm ![inkscape_02](https://user-images.githubusercontent.com/119288/53772950-9e427100-3ee8-11e9-9c89-beb0e8be0045.png)
  - On enregistre notre fichier au bon format : Fichier -> Enregistrer sous... et on choisi le type « Desktop Cutting Plotter (AutoCAD DXF R14) (*.dxf) »
  - On décoche le type "ROBO-Master", on coche le type "LWPOLYLINE", on choisi l'unité mm et on prend l'encodage CP1250 comme ci-après : ![inkscape_03](https://user-images.githubusercontent.com/119288/53772951-9e427100-3ee8-11e9-8665-875ce7a64ef4.png)
  - On valide pour enregistrer notre fichier et nous en avons fini avec Inkscape. N'hésitez pas à le laisser ouvert au cas où vous voudriez faire une retouche.
  - On ouvre LaserCut, puis on importe notre fichier .dxf (File -> Import...)
  - Il est possible de redimensionner sa forme dans le menu Draw -> Size, de faire une rotation avec Draw -> Rotate
  - Il est possible de simuler le découpage via le menu Laser -> Simulate
  - Une fois satisfait, cliquez sur Download, choisissez "Export file" pour enregistrer le fichier, puis "Download file" pour télécharger le fichier dans la découpeuse laser
  - Charger le panneau medium dans la découpeuse laser
  - Lancez la découpe en appuyant sur le bouton de la découpeuse

À compléter dans ce tutoriel :
  * Les étapes de préparation de la découpeuse laser (mise à zéro, allumage, ventilation)
  * Les possibilités de gravure
