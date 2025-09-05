# Accueil (Home)

> Point d’entrée pour **scanner un tag**, **naviguer** (flows, historique, tags), **émuler**, **gérer les périphériques** et **ouvrir les paramètres**.  
> L’écran écoute en continu le **NFC/RFID**.

> [!IMPORTANT]  
> L’écran comporte **8 éléments** interactifs.

---

## Sommaire

- [Vue d’ensemble](#-vue-densemble)
- [Layout & éléments](#-layout--éléments)
  - [Résumé express](#résumé-express)
  - [Détails](#détails)
- [Comportement NFC/RFID](#-comportement-nfcrfid)
- [Popup “Scan en cours”](#-popup-scan-en-cours)
- [États & événements](#-états--événements)
- [Accessibilité & feedback](#-accessibilité--feedback)
- [Télémétrie & logs (optionnel)](#-télémétrie--logs-optionnel)
- [Critères d’acceptation (DoD)](#-critères-dacceptation-dod)
- [Routes](#-routes)

---

## 🗺️ Vue d’ensemble

**Éléments présents :** Flows (HL), Historique (HR), **Cercle central (scan)**, Texte “Scannez un Tag”, **4 points** de chargement, **Périphérique externe** (si connecté), **Émulation** (BL), **Paramètres** (BR, long-press = Mode Hack).

---

## 🎛️ Layout & éléments

### Résumé express

| Élément                   | Emplacement                   | Icône/Visuel                                     | Appui court                   | Appui long (aide)                                    |
| ------------------------- | ----------------------------- | ------------------------------------------------ | ----------------------------- | ---------------------------------------------------- |
| **Flows**                 | Haut gauche                   | Nœuds/graph                                      | `flows`                       | Tooltip sous le bouton (*“Enchaînez des actions…”*)  |
| **Historique**            | Haut droit                    | Horloge                                          | `history`                     | Tooltip en bas (*“Derniers scans & actions”*)        |
| **Cercle central (scan)** | Centre                        | Cercle noir + antenne NFC, **respiration 1,6 s** | `tags` (liste façon contacts) | Tooltip vers le bas (*“Gérez vos tags…”*)            |
| **Texte**                 | Sous le cercle                | “Scannez un Tag”                                 | —                             | —                                                    |
| **4 points**              | Bas du cercle                 | Clignotement séquentiel                          | —                             | —                                                    |
| **Périphérique externe**  | Carte circulaire (si présent) | Pastille **état**                                | `device/{id}`                 | Tooltip (*“Contrôlez un périphérique…”*)             |
| **Émulation**             | Bas gauche                    | Puce                                             | `emulate`                     | Tooltip (*“Émulez un tag via HCE…”*)                 |
| **Paramètres**            | Bas droit                     | Engrenage                                        | `settings`                    | **Toggle Mode Hack** + changement couleur + snackbar |

> [!NOTE]  
> **Texte “Scannez un Tag”** : opacité **100 %** en *Idle*, **60 %** pendant le scan (+ haptique léger à l’ouverture de la popup).

#### État périphérique externe

| Couleur       | Signification  |
| ------------- | -------------- |
| 🟢 **Vert**   | Prêt           |
| 🟠 **Orange** | Initialisation |
| 🔴 **Rouge**  | Erreur         |

### Détails

<details>
<summary><strong>1) Flows</strong></summary>

* Icône : nœuds/graph (système nodal)  
* Tap → `flows`  
* Long-press → aide sous le bouton (*“Enchaînez des actions à partir d’un scan ou d’un événement système.”*), se ferme au relâchement + 1,5 s

</details>

<details>
<summary><strong>2) Historique</strong></summary>

* Icône : horloge  
* Tap → `history`  
* Long-press → aide en bas (*“Consultez vos derniers scans et actions.”*)

</details>

<details>
<summary><strong>3) Cercle central (scan)</strong></summary>

* Visuel : cercle noir + antenne NFC, **pulsation 1,6 s** (easing InOut)  
* Tap → `tags` (liste style “répertoire de contacts”)  
* Long-press → aide vers le bas (*“Gérez vos tags enregistrés, créez des fiches, lancez une action.”*)

</details>

<details>
<summary><strong>4) Texte “Scannez un Tag”</strong></summary>

* Idle : 100 %  
* Scan : 60 % + haptique léger à l’ouverture de la popup

</details>

<details>
<summary><strong>5) 4 points de chargement</strong></summary>

* Clignotent en séquence (≈ 250 ms/point), en boucle  
* Visibles en *Idle* et *Scan*, calés sur l’animation de respiration

</details>

<details>
<summary><strong>6) Périphérique externe</strong></summary>

* Affiché **uniquement** si un périphérique compatible est détecté (ex. Proxmark)  
* Tap → `device/{id}`  
* Long-press → aide (*“Lecture/écriture/diagnostic”*)  
* Pastille d’état : 🟢/🟠/🔴 (voir tableau)

</details>

<details>
<summary><strong>7) Émulation</strong></summary>

* Icône : puce  
* Tap → `emulate` (page dérivée de *Tag*, entièrement modifiable)  
* Long-press → aide (*“Émulez un tag compatible via HCE (limitations matérielles possibles).”*)

</details>

<details>
<summary><strong>8) Paramètres</strong></summary>

* Icône : engrenage  
* Tap → `settings`  
* Long-press → **toggle Mode Hack** + changement de couleur (ex. gris → vert acide) + snackbar *“Mode Hack activé/désactivé”* (**persisté**)

</details>

---

## 📡 Comportement NFC/RFID

> [!TIP]  
> **Foreground dispatch** actif : tout tag présenté est **détecté** puis **analysé**.

* **Mode par défaut (Hack OFF)** : lecture “propre” (UID, techno, NDEF) — **aucune attaque**.  
* **Mode Hack ON** : décodage avancé (essais de commandes supportées, heuristiques selon techno, et **périphérique externe** si présent).

> [!WARNING]  
> Respecter les limites **légales** et **matérielles** du matériel et des technologies ciblées.

---

## 🪄 Popup “Scan en cours”

S’affiche **plein écran** dès détection du tag.

* Cercle central + **3 points animés** (différents des 4 points *Idle*)  
* Texte : *“Ne retirez pas le tag tant que le scan n’est pas terminé…”*  
* **Logs** détaillés en temps réel (zone scroll) : techno, NDEF, essais Hack, erreurs  
* **Annulation** : *swipe-down* ou bouton *Annuler* → retour Accueil + log “Scan annulé”

**Fin de scan**  
* ✅ **Succès** → navigation auto vers `tag/{uid}` (payload : UID, techno, NDEF, métadonnées, diagnostics)  
* ⚠️ **Échec** → popup maintenue avec message + **Réessayer** / **Fermer**

---

## 🔀 États & événements (vue simple)

```mermaid
flowchart LR
    Idle((Accueil))
    Scan[[Popup Scan en cours]]
    TagPage[/tag/{uid}/]
    Route[/Route cible/]
    HackMode{Mode Hack}

    Idle -->|Tag détecté| Scan
    Scan -->|Succès| TagPage
    Scan -->|Annulation/Échec| Idle

    Idle -->|Tap Flows/History/Tags/Emulate/Settings/Device| Route
    Route --> Idle

    Idle -->|Long-press Paramètres| HackMode
    HackMode -->|Toggle ON/OFF (persisté)| Idle
```

---

## ♿ Accessibilité & feedback

* **Haptique** : début scan, fin scan, toggle Hack  
* **TalkBack** : `contentDescription` complet (ex. *“Périphérique externe : prêt / erreur”*)  
* **Contraste** : pastille état ≥ **AA**  
* **Réduire les animations** : `Paramètres → Accessibilité`

---

## 📈 Télémétrie & logs (optionnel)

Événements suggérés :  
`home_open`, `nfc_detected`, `scan_started`, `scan_succeeded`, `scan_failed`,  
`hackmode_toggled`, `nav_click(route)`, `device_status_changed(state)`.

> [!NOTE]  
> **Export texte** des logs de la popup pour le **debug** (optionnel).

---

## ✅ Critères d’acceptation (DoD)

* [ ] Tous les **taps** ouvrent la **bonne route**  
* [ ] Tous les **long-press** montrent l’**aide** et se referment correctement  
* [ ] **Mode Hack** : long-press sur **Paramètres**, **couleur** à jour, **persistance** OK  
* [ ] **Scan** : popup plein écran, logs live, navigation `tag/{uid}` au succès, annulation/erreur gérées  
* [ ] **Périphérique externe** : carte visible si présent, pastille 🟢/🟠/🔴 correcte, navigation détail OK

---

## 🔗 Routes

```
flows
history
tags
emulate
settings
device/{id}
tag/{uid}
```
