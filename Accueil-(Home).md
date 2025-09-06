# Accueil (Home)

> Point d’entrée pour **scanner un tag**, **naviguer** (flows, historique, tags), **émuler**, **gérer un périphérique externe** et **ouvrir les paramètres**.  
> L’écran écoute en continu le **NFC/RFID**.

> [!IMPORTANT]
> L’écran comporte **8 éléments** interactifs.

---

## Sommaire

- [Vue d’ensemble](#vue-densemble)
- [Layout & éléments](#layout--éléments)
  - [Résumé express](#résumé-express)
  - [Détails](#détails)
- [Comportement NFC/RFID](#comportement-nfcrfid)
- [Popup “Scan en cours”](#popup-scan-en-cours)
- [États & événements](#états--événements)
- [Accessibilité & feedback](#accessibilité--feedback)
- [Télémétrie & logs (optionnel)](#télémétrie--logs-optionnel)
- [Critères d’acceptation (DoD)](#critères-dacceptation-dod)
- [Routes](#routes)

---

## Vue d’ensemble

- **Haut** : **Flows** (HL), **Historique** (HR)
- **Centre** : **Cercle central “Scan”** (respiration) + **Texte “Scannez un Tag”** + **4 points** de chargement
- **Contextuel** : **Périphérique externe** (si connecté) avec pastille d’état
- **Bas** : **Émulation** (BL), **Paramètres** (BR, appui long = **Mode Hack**)

---

## Layout & éléments

### Résumé express

| Élément | Emplacement | Icône/Visuel | Tap (court) | Appui long (aide) |
|---|---|---|---|---|
| **Flows** | Haut gauche | Nœuds/graph | Ouvre `flows` | Tooltip sous le bouton (*“Chaînez des actions…”*) |
| **Historique** | Haut droit | Horloge | Ouvre `history` | Tooltip en bas (*“Derniers scans & actions”*) |
| **Cercle central (Scan)** | Centre | Cercle noir + antenne **respiration 1.6s** | Ouvre `tags` (liste façon contacts) | Tooltip vers le bas (*“Gérez vos tags…”*) |
| **Texte** | Sous le cercle | “Scannez un Tag” | — | — |
| **4 points** | Sous le texte | Clignotent en séquence | — | — |
| **Périphérique externe** | Carte circulaire (si présent) | Pastille état 🟢🟠🔴 | Ouvre `device/{id}` | Tooltip (*“Lecture/écriture/diag.”*) |
| **Émulation** | Bas gauche | Puce | Ouvre `emulate` | Tooltip (*“Émulez un tag via HCE…”*) |
| **Paramètres** | Bas droit | Engrenage | Ouvre `settings` | **Bascule Mode Hack** + changement couleur + snackbar |

> [!NOTE]
> **“Scannez un Tag”** : opacité **100 %** en *Idle*, **60 %** pendant un scan (retour haptique à l’ouverture de la popup).

#### État du périphérique externe

| Pastille | Signification |
|---|---|
| 🟢 **Vert** | Prêt |
| 🟠 **Orange** | Initialisation |
| 🔴 **Rouge** | Erreur |

---

### Détails

#### 1) Flows (HL)
- Icône : nœuds/graph
- **Tap** → `flows`
- **Long-press** → aide sous le bouton *(fermeture auto à relâchement + 1,5 s)*

#### 2) Historique (HR)
- Icône : horloge
- **Tap** → `history`
- **Long-press** → aide en bas *(“Consultez vos derniers scans et actions.”)*

#### 3) Cercle central (Scan)
- Visuel : cercle noir + antenne, **pulsation 1,6 s** (InOut)
- **Tap** → `tags` (liste style “répertoire”)
- **Long-press** → aide vers le bas *(“Gérez vos tags, créez des fiches…”)*

#### 4) Texte “Scannez un Tag”
- *Idle* : 100 % — *Scan* : 60 % + haptique léger

#### 5) 4 points de chargement
- 4 pastilles qui clignotent **en séquence** (~250 ms/point), synchronisées avec la respiration

#### 6) Périphérique externe (si présent)
- Carte circulaire + **pastille d’état** (voir tableau)
- **Tap** → `device/{id}`  
- **Long-press** → aide *(“Contrôlez un périphérique externe…”)*

#### 7) Émulation (BL)
- Icône : puce
- **Tap** → `emulate` (page dérivée de *Tag*, éditable)
- **Long-press** → aide *(“Émulez un tag via HCE (limitations matérielles).”)*

#### 8) Paramètres (BR)
- Icône : engrenage
- **Tap** → `settings`
- **Long-press** → **toggle Mode Hack** *(couleur ex. gris → vert acide)* + **snackbar** “Mode Hack activé/désactivé” *(persisté)*

---

## Comportement NFC/RFID

> [!TIP]
> **Foreground dispatch** actif sur Accueil : tout tag présenté est **détecté** et **analysé**.

- **Par défaut (Hack OFF)** : lecture “propre” (UID, techno, NDEF) — **aucune attaque**.
- **Hack ON** : décodage avancé (essais commandes supportées, heuristiques par techno, utilisation du **périphérique externe** si présent).

> [!WARNING]
> Respecter les limites **légales** et **matérielles** des technologies ciblées.

---

## Popup “Scan en cours”

S’affiche **plein écran** dès la détection.

- Cercle central + **3 points animés** (distincts des 4 points d’Idle)
- Texte : *“Ne retirez pas le tag tant que le scan n’est pas terminé…”*
- **Logs** détaillés en temps réel (zone scroll) : techno, NDEF, essais Hack, erreurs
- **Annulation** : *swipe-down* ou bouton **Annuler** → retour Accueil + log *“Scan annulé”*

**Issue du scan**
- ✅ **Succès** → navigation auto vers `tag/{uid}` *(payload : UID, techno, NDEF, métadonnées, diagnostics)*
- ⚠️ **Échec** → popup maintenue (message + **Réessayer** / **Fermer**)

---

## États & événements

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Idle

    Idle --> Scanning: Tag détecté
    Scanning --> TagPage: Lecture OK\nnavigate tag/{uid}
    Scanning --> Idle: Annuler / Échec

    Idle --> Flows: Tap Flows
    Idle --> History: Tap Historique
    Idle --> TagsList: Tap Cercle (Liste des tags)
    Idle --> Emulate: Tap Émulation
    Idle --> Settings: Tap Paramètres
    Idle --> Device: Tap Périphérique (si présent)
    Flows --> Idle: Back
    History --> Idle: Back
    TagsList --> Idle: Back
    Emulate --> Idle: Back
    Settings --> Idle: Back
    Device --> Idle: Back

    Settings --> Idle: Long-press → Toggle HackMode (persisté)
Accessibilité & feedback
Haptique : début/fin de scan, toggle Hack

TalkBack : contentDescription pour chaque bouton + état (ex. “Périphérique externe : prêt”)

Contrastes : pastille état ≥ AA

Réduire les animations : option dans Paramètres → Accessibilité (désactive respiration & clignotements)

Télémétrie & logs (optionnel)
Événements suggérés :
home_open, nfc_detected, scan_started, scan_succeeded, scan_failed,
hackmode_toggled, nav_click(route), device_status_changed(state).

[!NOTE]
Possibilité d’export texte des logs de la popup pour le debug.

Critères d’acceptation (DoD)
 Tous les taps ouvrent la bonne route

 Tous les long-press affichent une aide contextualisée et se referment correctement

 Mode Hack : long-press Paramètres, couleur mise à jour, persistance OK

 Scan : popup plein écran, logs live, navigation tag/{uid} au succès, annulation/erreur gérées

 Périphérique externe : carte visible uniquement si présent, pastille 🟢/🟠/🔴 correcte, navigation détail OK

 Accessibilité : labels TalkBack, contraste AA, option “réduire les animations”

Routes
bash
Copier le code
flows
history
tags
emulate
settings
device/{id}
tag/{uid}
makefile
Copier le code
::contentReference[oaicite:0]{index=0}