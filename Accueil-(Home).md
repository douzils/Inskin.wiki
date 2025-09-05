Objectif

Point d’entrée rapide pour scanner un tag, accéder aux listes (flows, historique, tags), démarrer l’émulation, gérer les périphériques externes et ouvrir les paramètres. L’écran écoute en permanence le NFC/RFID.

⚠️ L’écran comporte 8 éléments (tu en avais listé 7, mais il y en a bien 8).

Layout & éléments
1) Bouton Flows (coin haut gauche)

Icône : nœuds/graph (système nodal).

Appui court : navigue vers Liste des flows (route: flows).

Appui long : affiche un onglet d’aide sous le bouton (mini tooltip/badge) expliquant la fonctionnalité des flows (ex. “Enchaînez des actions à partir d’un scan ou d’un événement système.”). Disparaît au relâchement + 1,5 s.

2) Bouton Historique (coin haut droit)

Icône : horloge/historique.

Appui court : navigue vers Historique des tags (route: history).

Appui long : affiche un onglet d’aide en bas (“Consultez vos derniers scans et actions.”).

3) Cercle central (logo antenne NFC avec animation respiration)

Visuel : cercle noir + pictogramme antenne ronde (pulsation 1,6 s, easing InOut).

Appui court : ouvre Liste des tags (route: tags) — présentation type “répertoire de contacts”.

Appui long : onglet d’aide vers le bas (“Gérez vos tags enregistrés, créez des fiches, lancez une action.”).

4) Texte sous le cercle

Contenu : “Scannez un Tag”.

État :

Idle : opacité 100 %.

Scan en cours : opacité 60 % + mini vibration haptique à l’ouverture de la popup de scan.

5) Points de chargement (4 points)

Quatre points alignés qui clignotent en séquence en boucle (cadence ~250 ms par point).

Visibles en Idle et Scan en cours (synchronisés avec la respiration pour cohérence visuelle).

6) Périphérique externe (carte circulaire)

Affichage conditionnel : visible uniquement si un périphérique compatible est branché/détecté (ex. Proxmark).

Statut (pastille en haut-droite du cercle) :

Vert : prêt

Orange : initialisation

Rouge : erreur

Appui court : navigue vers Détail du périphérique (route: device/{id}).

Appui long : onglet d’aide (“Contrôlez un périphérique externe pour lecture/écriture/diagnostic.”).

7) Bouton Émulation (bas gauche)

Icône : puce.

Appui court : ouvre une page d’émulation dérivée de la page Tag, entièrement modifiable (route: emulate).

Appui long : onglet d’aide (“Émulez un tag compatible via HCE. Attention aux limitations matérielles.”).

8) Bouton Paramètres (bas droit)

Icône : engrenage.

Appui court : ouvre Paramètres (route: settings).

Appui long : active/désactive le Mode Hack (voir ci-dessous) et change la couleur de l’icône (ex. gris → vert acide). Snackbar : “Mode Hack activé/désactivé”. Persistance en préférences.

Écoute & comportement NFC/RFID

Accueil est en foreground dispatch : tout tag présenté est détecté et analysé.

Par défaut (Mode Hack OFF) : aucune attaque ; on lit proprement ce qui est accessible (NDEF/UID/techno).

Mode Hack ON : tentative de décodage avancé (brut, essais de commandes supportées, heuristiques selon techno/périphérique externe si présent). Toujours respecter les limites légales et matérielles.

Popup plein écran de scan en cours

S’affiche immédiatement à la détection (cover modal) :

Cercle central + trois points animés (différent des 4 points de l’Accueil pour signaler l’état “verrouillé sur tag”).

Texte : “Ne retirez pas le tag tant que le scan n’est pas terminé…”.

Zone logs (scroll) : traces détaillées en temps réel (ex. techno détectée, lecture NDEF, essais supplémentaires en mode Hack, erreurs).

Annulation : geste “swipe down” ou bouton Annuler (retour Accueil, log “Scan annulé par l’utilisateur”).

Fin de scan

Succès : navigation automatique vers Page Tag (route: tag/{uid}) avec payload (UID, techno, contenu NDEF, métadonnées, diagnostics).

Échec : popup reste avec message d’erreur et CTA “Réessayer” / “Fermer”.

États & machine d’événements (simplifiée)

Idle → (Tag détecté) → Scanning → (Succès) → Navigate(tag/{uid})

Idle → (Appui court sur icône) → Navigate(route)

Idle → (Appui long sur icône) → Tooltip/HoldSheet(route)

Settings Long-press → Toggle(HackMode) (persisté)

Accessibilité & Feedback

Haptique léger : début scan, fin scan, toggle Hack.

TalkBack : contentDescription pour chaque bouton + état (“Périphérique externe : prêt/en erreur”).

Contraste : pastille statut >= AA ; animations désactivables via Paramètres → Accessibilité.

Télémetrie & Logs (optionnel)

Événements : home_open, nfc_detected, scan_started, scan_succeeded, scan_failed, hackmode_toggled, nav_click(route), device_status_changed(state).

Logs popup persistables pour debug (export texte).

Critères d’acceptation (DoD)

Tous les appuis courts ouvrent la bonne route.

Tous les appuis longs affichent un onglet d’aide au bon endroit et le cachent correctement.

Le Mode Hack se toggle par appui long sur Paramètres, couleur d’icône mise à jour, persisté.

Scan : popup plein écran, logs en direct, navigation vers tag/{uid} au succès, gestion annulation/erreur.

Périphérique externe : carte visible uniquement si présent, pastille correcte (vert/orange/rouge), navigation vers détail.

Routes utilisées depuis l’Accueil

flows, history, tags, emulate, settings, device/{id}, tag/{uid}.