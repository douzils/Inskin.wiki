**_Objectif de la page_**

_Point d’entrée de l’application. Permet de scanner un tag, accéder aux sections Flows, Historique, Tags, émuler un tag, gérer un périphérique externe et ouvrir les paramètres. L’écran reste en écoute NFC/RFID en continu._

## Sommaire

Vue D'ensemble

Flows

Historique

Cercle central (Scan)

Texte “Scannez un Tag”

4 points d’animation

Périphérique externe

Émulation

Paramètres

Actions et déclencheurs

Notes particulières

### Vue d’ensemble
***


Haut gauche : Flows

Haut droit : Historique

Centre : Cercle de scan animé, texte “Scannez un Tag”, 4 points d’animation

Contextuel : Carte périphérique externe avec état

Bas gauche : Émulation

Bas droit : Paramètres (appui long = Mode Hack)

Flows

Icône de graphe en haut à gauche.

Tap : ouvre flows

Appui long : aide contextuelle

Historique

Icône d’horloge en haut à droite.

Tap : ouvre history

Appui long : aide

Cercle central (Scan)

Cercle animé en pulsation avec icône d’antenne.

Tap : ouvre tags (liste des tags)

Appui long : aide

Texte “Scannez un Tag”

Affiché sous le cercle central.

Opacité 100 % en veille, 60 % lors du scan

Vibration à l’ouverture de la popup de scan

4 points d’animation

Quatre pastilles qui s’animent en séquence, synchronisées avec le cercle.

Périphérique externe

Carte circulaire avec pastille d’état :

Vert = prêt

Orange = initialisation

Rouge = erreur

Tap : device/{id}

Appui long : aide

Émulation

Icône de puce en bas à gauche.

Tap : ouvre emulate

Appui long : aide (HCE, limites matérielles)

Paramètres

Icône engrenage en bas à droite.

Tap : ouvre settings

Appui long : active/désactive le Mode Hack (changement visuel, notification, persistant)

Actions et déclencheurs

Détection NFC :

Par défaut → lecture simple

Mode Hack → analyse avancée avec heuristiques

Popup de scan :

Cercle + points, texte et logs temps réel

Succès → ouvre tag/{uid}

Échec → réessayer ou fermer

Navigation rapide :

Flows → flows

Historique → history

Cercle → tags

Périphérique → device/{id}

Émulation → emulate

Paramètres → settings

Appui long Paramètres → HackMode
