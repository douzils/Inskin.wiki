> Page centrée sur **un tag scanné** : infos techniques + **actions rapides** (copier, émuler, formater, écrire) + navigation (historique, liste, détail).  
> Respecte les préférences d’accessibilité (réduction d’animations, contrastes).

> [!IMPORTANT]
> Cette page propose une **vue détaillée** et **structurée par catégories**, toutes **repliables**.  
> **Interactions universelles :**
> - **Tap sur une *valeur*** → **copie** dans le presse-papier.
> - **Appui long sur le *nom*** d’un détail → **Aide globale** (définition, usage).
> - **Appui long sur la *valeur*** → **Aide contextuelle** (liée au tag scanné).
> - **Bouton “Plein écran”** (si présent) → ouvre la donnée en **vue totale** (hex dump, liste, etc.).

---

## 🧭 Sommaire
- [En-tête (icône, nom, stockage)](#-en-tête-icône-nom-stockage)
- [Catégories de détails (repliables)](#-catégories-de-détails-repliables)
  - [Identification & métadonnées](#identification--métadonnées)
  - [Protocole & paramètres radio](#protocole--paramètres-radio)
  - [Mémoire & structure](#mémoire--structure)
  - [NDEF (si présent)](#ndef-si-présent)
  - [Sécurité & contrôle d’accès](#sécurité--contrôle-daccès)
  - [Authenticité & intégrité](#authenticité--intégrité)
  - [Compteurs & diagnostics](#compteurs--diagnostics)
  - [Spécifique par famille](#spécifique-par-famille)
  - [Données brutes (plein écran)](#données-brutes-plein-écran)
  - [Périphérique externe (si connecté)](#périphérique-externe-si-connecté)
  - [Journal de lecture (optionnel)](#journal-de-lecture-optionnel)
- [Exemple d’interactions : MIFARE Classic](#exemple-dinteractions--mifare-classic)
- [Critères d’acceptation (DoD)](#critères-dacceptation-dod)
- [Routes](#routes)

---

## 🧱 En-tête (icône, nom, stockage)

```

┌────────────────────────────┐
│  🏷️ Icône du tag           │  ← (gauche)
└────────────────────────────┘───────────────────────────────────────
**Nom du tag**                                   (tap = copier, long-press = renommer)
Stockage utilisé : **{{USED}} / {{TOTAL}}**      (tap = bits ↔ blocs ↔ %, long-press = aide unités)

```

- **Icône du tag** (haut-gauche) : configurable depuis la page Tag.
- **Nom** (à droite de l’icône) : par défaut *Type + numéro* (ex. *NTAG215 #0042*).
- **Stockage** (sous le nom) : chiffres **lisibles** + **barre** dans la section *Mémoire & structure*.

---

## 📚 Catégories de détails (repliables)

> Chaque section ci-dessous est un `<details>` repliable.  
> **Tap = copier la valeur** · **Long-press (nom) = Aide globale** · **Long-press (valeur) = Aide contextuelle**.

### Identification & métadonnées
<details><summary>Ouvrir / Replier</summary>

| Détail (tap nom = aide)      | Valeur (tap = copier) | Notes |
|---|---|---|
| **UID / IDm / TID**          | `{{UID}}`             | Longueur adaptée à la techno |
| **Famille / Type**           | `{{FAMILY}}`          | NFC Type 1/2/3/4/5, 14443 A/B, 15693, FeliCa, EPC Gen2… |
| **IC / Modèle**              | `{{IC_MODEL}}`        | Ex. NTAG213, MF1S50, DESFire EV2, ST25DV… |
| **Fabricant**                | `{{MANUFACTURER}}`    | Dérivé du code IC / TID |
| **Capacité annoncée**        | `{{CAPACITY}}`        | Ex. 888 B, 1K/4K (Classic), blocs/pages |
| **NDEF support**             | `{{NDEF_SUPPORT}}`    | Oui/Non, RO/RW |
| **Date/Lot (si présent)**    | `{{BATCH_DATE}}`      | Topaz/Ultralight pages fabricant, TID UHF |

</details>

### Protocole & paramètres radio
<details><summary>Ouvrir / Replier</summary>

| Détail | Valeur | Notes |
|---|---|---|
| **ATQA/SAK** (14443A) | `{{ATQA}} / {{SAK}}` | Type, cascade UID |
| **ATS / Historical Bytes** | `{{ATS}}` | FSCI/FWI/SFGI, options |
| **DSFID / AFI** (15693) | `{{DSFID}} / {{AFI}}` | Filtrage d’app |
| **Params UHF** | `{{DR/BLF/M}}` | Débits, modulations |
| **RSSI / Phase (si dispo)** | `{{RSSI}} / {{PHASE}}` | Mesures lecteur |
| **Anticollision / Frame** | `{{ANTI}}` | Selon norme |

</details>

### Mémoire & structure
<details><summary>Ouvrir / Replier</summary>

| Détail | Valeur | Notes |
|---|---|---|
| **Organisation** | `{{SECTORS}} / {{BLOCKS}} / {{PAGES}}` | Selon techno |
| **Taille bloc/page** | `{{BLOCK_SIZE}}` | Octets |
| **Lock bits (statique/dyn.)** | `{{LOCKS}}` | Zones verrouillées |
| **CC / Files (T2/T4/15693)** | `{{CC_INFO}}` | Mapping NDEF |
| **Barre de stockage** | `■■■■□□□□` | Système / Sécurité / Données / Libre |

> **Plein écran** : Carte mémoire / hexdump (voir *Données brutes*).

</details>

### NDEF (si présent)
<details><summary>Ouvrir / Replier</summary>

| Détail | Valeur | Notes |
|---|---|---|
| **Présence** | `{{NDEF_PRESENT}}` | Oui/Non, RW/RO |
| **Taille (max / actuelle)** | `{{NDEF_CAP}} / {{NDEF_LEN}}` | Octets |
| **Records** | `{{NDEF_RECORDS_COUNT}}` | Tap → copie, Plein écran → liste |
| **AAR / Handover / MIME** | `{{AAR_HANDOVER}}` | Si applicable |

</details>

### Sécurité & contrôle d’accès
<details><summary>Ouvrir / Replier</summary>

| Détail | Valeur | Notes |
|---|---|---|
| **État global** | `{{SEC_STATE}}` | 🔓 / 🔒R / 🔒W / 🔒RW |
| **Mots de passe / PACK** | `{{PWD_PACK}}` | NTAG/Ultralight |
| **AUTH0 / AUTHLIM** | `{{AUTH0_AUTHLIM}}` | Zones protégées / tentatives |
| **Clés connues (si fournies)** | `{{KNOWN_KEYS}}` | Classic/DESFire |
| **Access bits / File perms** | `{{ACCESS_PERMS}}` | Binaire + lisible |
| **Verrous définitifs** | `{{PERMALOCK}}` | Oui/Non (précaution) |

> **Appui long (nom “État global”)** → fiche : modes de protection.  
> **Appui long (valeur)** → interprétation pour **ce tag** (zones réellement bloquées, risques).

</details>

### Authenticité & intégrité
<details><summary>Ouvrir / Replier</summary>

| Détail | Valeur | Notes |
|---|---|---|
| **Signature d’originalité** | `{{ECC_SIG}}` | Si support (NTAG, ST25…) |
| **Tamper / Wire break** | `{{TAMPER}}` | Intact / Rompu |
| **Checksum / Tearing** | `{{TEARING}}` | Erreurs d’écriture |

</details>

### Compteurs & diagnostics
<details><summary>Ouvrir / Replier</summary>

| Détail | Valeur | Notes |
|---|---|---|
| **NFC Counter** | `{{NFC_COUNTER}}` | Incrément lecture |
| **Essais restants** | `{{RETRY_LEFT}}` | AUTHLIM/lockouts |
| **Dernière lecture** | `{{LAST_READ_TS}}` | Timestamp |
| **Latences / RTT** | `{{LATENCY}}` | ms (si dispo) |

</details>

### Spécifique par famille
<details><summary>Ouvrir / Replier</summary>

**Type 2 / NTAG / Ultralight**
- **Pages fabricant** : `{{MF_PAGES}}` (UID, lot/date)  
- **Mirroring UID/CTR** : `{{MIRROR}}`  
- **Config (CFGLCK/AUTH0/….)** : `{{CFG}}`

**MIFARE Classic**
- **ATQA/SAK** : `{{ATQA}}/{{SAK}}`  
- **Sectors / Blocks** : `{{SECTORS}} / {{BLOCKS}}`  
- **Access bits** : `{{ACCESS_BITS}}`  
- **Keys connus ?** : `{{HAS_KEYS}}`  
- **Value blocks** : `{{VBLKS}}`

**MIFARE DESFire**
- **GetVersion** : `{{IC/FAB/DATE}}`  
- **Apps (AIDs)** : `{{AIDS}}`  
- **Fichiers & Settings** : `{{FILES}}` (comm mode, RW, clés)

**FeliCa (Type 3)**
- **IDm / PMm** : `{{IDM}} / {{PMM}}`  
- **System/Service codes** : `{{SCODES}}`

**ISO 15693 (Type 5)**
- **UID** : `{{UID}}` · **DSFID/AFI** : `{{DSFID}}/{{AFI}}`  
- **EAS / Privacy / PW** : `{{EAS_PRIV}}`

**UHF EPC Gen2**
- **EPC / TID / USER** : `{{EPC}} / {{TID}} / {{USER_LEN}}`  
- **Access/Kill PW** : `{{PW_STATE}}`  
- **RSSI / Canal** : `{{RSSI}} / {{CH}}`

**LF (125/134 kHz)**  
- **Format Wiegand** : `{{W26/W34}}`  
- **Facility / Card** : `{{FC}} / {{CN}}`  
- **T5577 Config** : `{{T55_CFG}}`

</details>

### Données brutes (plein écran)
<details><summary>Ouvrir / Replier</summary>

- **Hexdump** (sélection par zone : système / NDEF / données / sécurité)  
- **Map mémoire** (grille blocs/pages, couleurs par type de contenu)  
- **Export** : `.bin` / `.txt` (si activé)

</details>

### Périphérique externe (si connecté)
<details><summary>Ouvrir / Replier</summary>

- **Appareil** : `{{DEVICE_NAME}}` (ex. Proxmark) — **Statut** : 🟢 / 🟠 / 🔴  
- **Profil** actif : `{{PROFILE}}` (lecture/écriture/diag)  
- **Journal liaison** : vitesse, erreurs, temps

</details>

### Journal de lecture (optionnel)
<details><summary>Ouvrir / Replier</summary>

- **Étapes** : détection → init → lecture → (auth) → décodage → rendu  
- **Logs** en temps réel (tap = copie, plein écran)

</details>

---

## 🧪 Exemple d’interactions : MIFARE Classic

- **Tap** sur **Type** → copie `MIFARE Classic 1K`.  
- **Appui long sur *Type*** → fiche *“Qu’est-ce qu’un MIFARE Classic ?”* (sectors/blocs, clés A/B, access bits, value blocks…).  
- **Appui long sur la *valeur* “MIFARE Classic 1K”** → détails **contextuels** : *ce tag* a **16 secteurs**, **64 blocs**, **keys par défaut détectées** sur S0..S3, **blocs en RO** sur S15.

---

## ✅ Critères d’acceptation (DoD)

- [ ] En-tête : **icône** (gauche), **nom** (droite, tap=copy, long-press=rename), **stockage** (tap=unités).  
- [ ] Toutes les **catégories** sont **repliables** et **se souviennent** du dernier état (optionnel).  
- [ ] **Tap sur valeurs** = **copie**, **appui long sur noms** = **aide globale**, **appui long sur valeurs** = **aide contextuelle**.  
- [ ] **Données brutes** et **cartes mémoire** ouvrables en **plein écran**.  
- [ ] Champs **spécifiques par famille** affichés uniquement si pertinents.  
- [ ] Accessibilité : labels TalkBack complets, contrastes OK, animations réduites si demandé.

---

## 🔗 Routes

```

tag/{uid}/details      (cette page)
tag/{uid}/raw          (plein écran : hexdump / map)
help/{topic}           (aide globale)
help/{topic}?ctx={uid} (aide contextuelle)

```
```
