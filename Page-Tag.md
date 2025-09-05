# Page **Tag** (Détail)

> Page centrée sur **un tag scanné** : infos techniques + **actions rapides** (copier, émuler, formater, écrire) + navigation (historique, liste, détail).  
> Respecte les préférences d’accessibilité (réduction d’animations, contrastes).

> [!IMPORTANT]  
> Cette page comporte **17 éléments** interactifs.

---

## 🧭 Sommaire

- [Vue d’ensemble](#-vue-densemble)
- [Layout & éléments](#-layout--éléments)
  - [Résumé express](#résumé-express)
  - [Détails des 17 éléments](#détails-des-17-éléments)
- [🔐 Sécurité (cadenas)](#-sécurité-cadenas)
- [💾 Stockage & visualisation](#-stockage--visualisation)
- [🔀 États & événements](#-états--événements)
- [♿ Accessibilité & feedback](#-accessibilité--feedback)
- [📈 Télémétrie](#-télémétrie)
- [✅ Critères d’acceptation](#-critères-dacceptation)
- [🔗 Routes](#-routes)

---

## 🗺️ Vue d’ensemble

- **Haut** : Retour · Historique · Type · Infos secteurs · UID  
- **Centre** : Cercle + icône (custom) + **Cadenas** (sécurité)  
- **Bas** : Nom · Stockage utilisé · **Barre + Légende** · Plus d’infos → **Chevron** (détail)

---

## 🎛️ Layout & éléments

### Résumé express

|  # | Élément               | Emplacement       | Icône/Visuel                  | Tap (court)                 | Long-press (aide)            |
| -: | --------------------- | ----------------- | ----------------------------- | --------------------------- | ---------------------------- |
|  1 | **Retour**            | Haut gauche       | Chevron ◀                     | Accueil                     | —                            |
|  2 | **Historique**        | Haut droit        | Horloge                       | `history`                   | Panneau d’aide (bas)         |
|  3 | **Type du tag**       | Haut centre       | Libellé type                  | Copie du type               | Aide sur le type             |
|  4 | **Infos secteurs**    | Sous le type      | `#secteurs / #blocs / B/bloc` | Copie                       | Aide structure + cas du tag  |
|  5 | **UID**               | Sous infos        | UID formaté                   | Copie UID                   | Aide “Qu’est-ce qu’un UID ?” |
|  6 | **Copier**            | Rang 1/4 à gauche | Icône copie                   | Attente de scan (clone)     | Aide limites                 |
|  7 | **Émuler**            | Rang 2/4 à gauche | Puce                          | ON/OFF émulation            | Aide HCE & limites           |
|  8 | **Formater**          | Rang 3/4 à droite | Gomme/disque                  | Attente de scan             | Aide portée/risques          |
|  9 | **Écrire**            | Rang 4/4 à droite | Stylo                         | Ouvre page d’écriture       | Aide gabarits/encodage       |
| 10 | **Cercle + icône**    | Centre            | Antenne NFC (par défaut)      | Liste des tags              | Picker d’icônes              |
| 11 | **Cadenas**           | Coin HD du cercle | R/W + couleurs                | Popup sécurité              | Aide protections             |
| 12 | **Nom du tag**        | Sous le cercle    | Texte                         | Copie                       | Renommer                     |
| 13 | **Stockage utilisé**  | Sous le nom       | utilisé/total                 | Alterne bits/blocs/%        | Aide unités                  |
| 14 | **Barre de stockage** | Sous #13          | Segments colorés              | Détail/simplification       | Vue brute colorisée          |
| 15 | **Légende**           | Sous la barre     | Pastilles                     | Affiche %                   | Glossaire                    |
| 16 | **Plus d’infos**      | Pied de page      | Lien texte                    | Scroll vers détail          | —                            |
| 17 | **Chevron détail**    | Sous #16          | Chevron ▼                     | Scroll vers détail          | —                            |

> [!NOTE]  
> **Émulation ON** → anneau **vert pointillé** autour du cercle. Tap à nouveau → **OFF**.

---

## Détails des 17 éléments

1) **Retour** — Chevron ◀ → Accueil  
2) **Historique** — Tap : `history` · Long-press : info-bulle bas  
3) **Type du tag** — Tap : copie · Long-press : fiche “type”  
4) **Infos secteurs** — Tap : copie · Long-press : secteurs/blocs + spécificités du tag  
5) **UID** — Tap : copie · Long-press : rôle/limites de l’UID  
6) **Copier le tag** — Tap : écran d’attente (présenter le tag cible) · Long-press : copiable selon techno/ACL/clefs  
7) **Émuler le tag** — Tap : ON/OFF (anneau animé) · Long-press : HCE & compatibilités  
8) **Formater le tag** — Tap : écran d’attente + confirmation · Long-press : portée (NDEF, blocs, clefs)  
9) **Écrire sur le tag** — Tap : page d’écriture (NDEF/RAW) · Long-press : gabarits, encodage, preview  
10) **Cercle + icône** — Tap : liste des tags · Long-press : sélecteur d’icônes  
11) **Cadenas (sécurité)** — Voir section Sécurité (états, badges **R/W**, popup)  
12) **Nom du tag** — Par défaut : *Type + numéro* (ex. “NTAG215 #0042”) · Tap : copie · Long-press : renommer  
13) **Stockage utilisé** — Tap : alterne **bits ↔ blocs ↔ %** · Long-press : aide unités  
14) **Barre de stockage** — Segments : **Système** (🟧), **Sécurité** (🟥), **Données** (🟦), **Libre** (⬜) · Tap : +/- détail · Long-press : vue brute par blocs/secteurs  
15) **Légende** — Tap : affiche les **%** · Long-press : glossaire (NDEF, TLV, ACL, keys…)  
16) **Plus d’informations** — Tap : scroll vers la **section de détail**  
17) **Chevron vers détail** — Tap : scroll vers la **section de détail**

---

## 🔐 Sécurité (cadenas)

**États visuels**

| État                   | Icône & fond                    | Badges latéraux                                  |
| ---------------------- | --------------------------------| ------------------------------------------------ |
| **Non sécurisé**       | Cadenas **ouvert**, fond **vert** | —                                               |
| **Sécurisé**           | Cadenas **fermé**, fond **gris**  | **R** = lecture protégée · **W** = écriture protégée |
| **Mot de passe connu** | Fond **orange**                   | Selon protections                                |

**Popup “Sécurité” (tap)**  
Champs : *Mot de passe actuel* (si verrouillé), *Nouveau*, *Confirmation*  
Options : **Se souvenir**, **Lecture**, **Écriture**  
Actions : **Annuler**, **Valider**

> [!WARNING]  
> Certaines protections sont **irréversibles** selon la techno. Demander une **confirmation explicite**.

---

## 💾 Stockage & visualisation

- **Stockage utilisé** : alterne **bits**, **blocs**, **%**  
- **Barre segmentée** (ex.) : Système ~15 % · Sécurité ~25 % · Données ~30 % · Libre = reste  
- **Légende** : pastilles + **%** (optionnels)

---

## 🔀 États & événements (diagramme compact)

```mermaid
flowchart LR
    Viewing((Tag - Vue))
    CopyWait[[Attente copie]]
    Emulating{{Émulation ON}}
    FormatWait[[Attente formatage]]
    WritePage[/Écriture/]
    SecPopup["Popup sécurité"]
    TagsList[/Liste des tags/]

    Viewing -->|Copier| CopyWait
    Viewing -->|Émuler (ON)| Emulating
    Viewing -->|Formater| FormatWait
    Viewing -->|Écrire| WritePage
    Viewing -->|Cadenas| SecPopup
    Viewing -->|Cercle + icône| TagsList

    CopyWait -->|OK / Annuler / Échec| Viewing
    Emulating -->|Émuler (OFF)| Viewing
    FormatWait -->|OK / Annuler / Échec| Viewing
    WritePage -->|Back| Viewing
    SecPopup -->|Valider / Annuler| Viewing
    TagsList -->|Back| Viewing
```

---

## ♿ Accessibilité & feedback

- **Haptique** : copies, ON/OFF émulation, validation sécurité  
- **TalkBack** : `contentDescription` complets (ex. *“Sécurité : écriture protégée, mot de passe connu”*)  
- **Réduction d’animations** : option pour désactiver la rotation de l’anneau  
- **Contrastes** : pastilles/segments ≥ **AA**

---

## 📈 Télémétrie

`tag_open`, `copy_requested`, `copy_completed`, `emulation_on`, `emulation_off`,  
`format_requested`, `format_completed`, `write_open`, `security_open`, `security_applied`,  
`name_changed`, `unit_toggled(bits|blocks|percent)`, `legend_percent_shown`.

---

## ✅ Critères d’acceptation

- [ ] **Retour** → Accueil ; **Historique** → `history`  
- [ ] **Type / Secteurs / UID / Nom** : tap = **copie**, long-press = **aide** (ou **renommer** pour Nom)  
- [ ] **Copier / Émuler / Formater / Écrire** : tap = action, long-press = aide  
- [ ] **Émulation** : anneau vert animé ON/OFF conforme  
- [ ] **Cadenas** : états (vert/gris/orange) + badges **R/W** ; **popup** complète  
- [ ] **Stockage** : unités OK ; barre segmentée + légende avec %  
- [ ] **Plus d’infos / Chevron** : scroll vers la section **Détail**  
- [ ] **Accessibilité** : labels TalkBack, contrastes, retours haptiques

---

## 🔗 Routes

```
home
history
tags            (liste)
tag/{uid}       (cette page)
copy_wait
format_wait
write
```
