# Page **Tag** (Détail)

> Page centrée sur **un tag scanné** : infos techniques + **actions rapides** (copier, émuler, formater, écrire) + navigation vers historique, liste et détail.  
> L’écran respecte les préférences d’accessibilité (réduction d’animations, contrastes).

> [!IMPORTANT]  
> Cette page comporte **17 éléments** interactifs.

---

## Sommaire

- [Vue d’ensemble](#vue-densemble)
- [Layout & éléments](#layout--elements)
  - [Resume express](#resume-express)
  - [Details des 17 elements](#details-des-17-elements)
- [Securite (cadenas)](#securite-cadenas)
- [Stockage & visualisation](#stockage--visualisation)
- [Etats & evenements](#etats--evenements)
- [Accessibilite & feedback](#accessibilite--feedback)
- [Telemetrie (optionnel)](#telemetrie-optionnel)
- [Criteres d’acceptation (DoD)](#criteres-dacceptation-dod)
- [Routes](#routes)

---

## Vue d’ensemble

- **Haut** : Retour, Historique, Type, Infos secteurs, UID  
- **Centre** : Cercle + icône (custom) + **Cadenas** (sécurité)  
- **Bas** : Nom, Stockage utilisé, **Barre + Légende**, “Plus d’infos” → **Chevron** vers le détail

---

## Layout & éléments

### Resume express

|  # | Élément               | Emplacement       | Icône/Visuel                  | Tap (court)                 | Long-press (aide)            |
| -: | --------------------- | ----------------- | ----------------------------- | --------------------------- | ---------------------------- |
|  1 | **Retour**            | Haut gauche       | Chevron ◀                     | Accueil                     | —                            |
|  2 | **Historique**        | Haut droit        | Horloge                       | `history`                   | Panneau d’aide bas           |
|  3 | **Type du tag**       | Haut centre       | Libellé type                  | **Copie** du type           | Aide sur le type             |
|  4 | **Infos secteurs**    | Sous le type      | `#secteurs / #blocs / B/bloc` | **Copie**                   | Aide structure + cas du tag  |
|  5 | **UID**               | Sous infos        | UID formaté                   | **Copie UID**               | Aide “Qu’est-ce qu’un UID ?” |
|  6 | **Copier**            | Rang 1/4 à gauche | Icône “copie”                 | **Attente de scan** (clone) | Aide sur limites             |
|  7 | **Émuler**            | Rang 2/4 à gauche | Puce                          | **ON/OFF** émulation        | Aide HCE & limites           |
|  8 | **Formater**          | Rang 3/4 à droite | Gomme/disque                  | **Attente de scan**         | Aide portée/risques          |
|  9 | **Écrire**            | Rang 4/4 à droite | Stylo                         | Ouvre **page d’écriture**   | Aide gabarits/encodage       |
| 10 | **Cercle + icône**    | Centre            | Antenne NFC (par défaut)      | **Liste des tags**          | **Picker d’icônes**          |
| 11 | **Cadenas**           | Coin HD du cercle | R/W + couleurs                | **Popup sécurité**          | Aide protections             |
| 12 | **Nom du tag**        | Sous le cercle    | Texte                         | **Copie**                   | **Renommer**                 |
| 13 | **Stockage utilisé**  | Sous le nom       | utilisé/total                 | Alterne **bits/blocs/%**    | Aide unités                  |
| 14 | **Barre de stockage** | Sous #13          | Segments colorés              | Détail/simplification       | Vue brute colorisée          |
| 15 | **Légende**           | Sous la barre     | Pastilles                     | Affiche **%**               | Glossaire                    |
| 16 | **Plus d’infos**      | Pied de page      | Lien texte                    | Scroll vers **détail**      | —                            |
| 17 | **Chevron détail**    | Sous #16          | Chevron ▼                     | Scroll vers **détail**      | —                            |

> [!NOTE]  
> **Émulation ON** : anneau **vert pointillé** qui tourne autour du cercle. Tap à nouveau → **OFF**.

---

### Details des 17 elements

1) **Retour** — Chevron ◀ → Accueil  
2) **Historique** — Tap : `history` · Long-press : info-bulle bas  
3) **Type du tag** — Tap : **copie** · Long-press : fiche “type”  
4) **Infos secteurs** — Tap : **copie** · Long-press : secteurs/blocs + spécificités du tag scanné  
5) **UID** — Tap : **copie** · Long-press : rôle/limites de l’UID  
6) **Copier le tag** — Tap : **écran d’attente** (présenter le tag cible) · Long-press : ce qui est copiable (techno/ACL/clés)  
7) **Émuler le tag** — Tap : **ON/OFF** (anneau animé) · Long-press : HCE & compatibilités  
8) **Formater le tag** — Tap : **écran d’attente** + confirmation · Long-press : portée (NDEF, blocs, clés)  
9) **Écrire sur le tag** — Tap : **page d’écriture** (NDEF/RAW) · Long-press : gabarits, encodage, preview  
10) **Cercle + icône** — Tap : **liste des tags** · Long-press : **sélecteur d’icônes**  
11) **Cadenas (sécurité)** — Voir section **Sécurité** (états, badges **R/W**, popup)  
12) **Nom du tag** — Par défaut : *Type + numéro* (ex. “NTAG215 #0042”) · Tap : **copie** · Long-press : **renommer**  
13) **Stockage utilisé** — Tap : alterne **bits ↔ blocs ↔ %** · Long-press : aide unités  
14) **Barre de stockage** — Segments : **Système** (orange), **Sécurité** (rouge), **Données** (bleu), **Libre** (gris) · Tap : plus/moins de détail · Long-press : **vue brute** par blocs/secteurs  
15) **Légende** — Tap : affiche les **%** · Long-press : glossaire (NDEF, TLV, ACL, keys…)  
16) **Plus d’informations** — Tap : scroll vers la **section de détail**  
17) **Chevron vers détail** — Tap : scroll vers la **section de détail**

---

## Securite (cadenas)

**États visuels**

| État                   | Icône & couleur                   | Badges                                              |
| ---------------------- | --------------------------------- | --------------------------------------------------- |
| **Non sécurisé**       | Cadenas **ouvert**, fond **vert** | —                                                   |
| **Sécurisé**           | Cadenas **fermé**, fond **gris**  | **R** = lecture protégée, **W** = écriture protégée |
| **Mot de passe connu** | Fond **orange**                   | Selon protections                                   |

**Popup “Sécurité” (tap)**  
Champs : *Mot de passe actuel* (si verrouillé), *Nouveau mot de passe*, *Confirmation*  
Options : **Se souvenir**, **Lecture**, **Écriture**  
Actions : **Annuler**, **Valider**

> [!WARNING]  
> Certaines protections sont **irréversibles** selon la techno. Demander **confirmation explicite**.

---

## Stockage & visualisation

- **Stockage utilisé** : alterne **bits**, **blocs**, **%**
- **Barre segmentée** (ex.) : Système ~15 %, Sécurité ~25 %, Données ~30 %, Libre = reste
- **Légende** : pastilles + **%** (optionnels)

---

## Etats & evenements

```mermaid
stateDiagram-v2
    [*] --> Viewing

    Viewing --> CopyWait: Tap "Copier"
    CopyWait --> Viewing: Clone done / cancel / fail

    Viewing --> Emulating: Tap "Émuler" (ON)
    Emulating --> Viewing: Tap "Émuler" (OFF)

    Viewing --> FormatWait: Tap "Formater"
    FormatWait --> Viewing: Format done / cancel / fail

    Viewing --> WritePage: Tap "Écrire"
    WritePage --> Viewing: Back

    Viewing --> SecurityPopup: Tap "Cadenas"
    SecurityPopup --> Viewing: Valider / Annuler

    Viewing --> TagsList: Tap "Cercle + icône"
    TagsList --> Viewing: Back
