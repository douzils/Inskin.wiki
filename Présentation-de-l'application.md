<!-- =========================================================
=                        SOMMAIRE GLOBAL                     =
========================================================= -->

<p align="center">
  <a href="#accueil-home"><img src="https://img.shields.io/badge/Page-Accueil-16a34a?style=for-the-badge"></a>
  <a href="#page-dattente-de-scan"><img src="https://img.shields.io/badge/Page-Attente%20de%20scan-64748b?style=for-the-badge"></a>
  <a href="#page-de-scan-en-cours"><img src="https://img.shields.io/badge/Page-Scan%20en%20cours-f59e0b?style=for-the-badge"></a>
  <a href="#page-du-tag"><img src="https://img.shields.io/badge/Page-Tag-7c3aed?style=for-the-badge"></a>
  <a href="#page-de-tag-detail"><img src="https://img.shields.io/badge/Page-Tag%20(d%C3%A9tails)-9333ea?style=for-the-badge"></a>
  <a href="#page-demulation"><img src="https://img.shields.io/badge/Page-%C3%89mulation-0ea5e9?style=for-the-badge"></a>
  <a href="#page-decriture"><img src="https://img.shields.io/badge/Page-%C3%89criture-ef4444?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#page-historique"><img src="https://img.shields.io/badge/Page-Historique-334155?style=for-the-badge"></a>
  <a href="#page-flows"><img src="https://img.shields.io/badge/Page-Flows-0ea5e9?style=for-the-badge"></a>
  <a href="#page-creation-flows"><img src="https://img.shields.io/badge/Page-Cr%C3%A9ation%20de%20Flows-14b8a6?style=for-the-badge"></a>
  <a href="#page-repertoire"><img src="https://img.shields.io/badge/Page-R%C3%A9pertoire-16a34a?style=for-the-badge"></a>
  <a href="#page-proxmark"><img src="https://img.shields.io/badge/Page-Proxmark-ef4444?style=for-the-badge"></a>
  <a href="#page-parametres"><img src="https://img.shields.io/badge/Page-Param%C3%A8tres-64748b?style=for-the-badge"></a>
</p>

---

<a id="accueil-home"></a>
# Accueil (Home)

<p align="center">
  <a href="#accueil-home"><img src="https://img.shields.io/badge/Etat-Listening%20NFC%2FRFID-16a34a?style=for-the-badge"></a>
  <a href="#accueil-home-actions"><img src="https://img.shields.io/badge/Actions-Scan%20•%20Emulate%20•%20Logs-2563eb?style=for-the-badge"></a>
  <a href="#8-parametres--mode-hack"><img src="https://img.shields.io/badge/Mode-Normal%20%7C%20Hack-f97316?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif  
> Point d’entrée : scanner un tag, accéder à **Flows**, **Historique**, **Tags**, **Émulation**, gérer un **périphérique externe**, ouvrir **Paramètres**.  
> Écoute **NFC/RFID** en continu.

## Vue d’ensemble
<table>
  <thead>
    <tr>
      <th></th><th>N°</th><th>Élément</th><th>Emplacement</th><th>Icône</th><th>Action (Tap)</th><th>Appui long</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="8" valign="top" align="center">
        <img src="https://github.com/user-attachments/assets/a99f9811-f0fc-4a94-9991-d42d11b5caf5" alt="Accueil" width="260"><br>
        <sub>— Aperçu de l’écran d’accueil —</sub>
      </td>
      <td>1</td><td><a href="#page-flows"><strong>Flows</strong></a></td><td>Haut gauche</td><td>graphe</td><td><code>flows</code></td><td>Aide</td>
    </tr>
    <tr><td>2</td><td><a href="#page-historique"><strong>Historique</strong></a></td><td>Haut droit</td><td>horloge</td><td><code>history</code></td><td>Aide</td></tr>
    <tr><td>3</td><td><strong>Cercle central</strong></td><td>Centre</td><td>cercle</td><td><code>tags</code></td><td>Aide dirigée</td></tr>
    <tr><td>4</td><td><strong>Texte “Scannez un Tag”</strong></td><td>Centre</td><td>texte</td><td>—</td><td>—</td></tr>
    <tr><td>5</td><td><strong>4 points animés</strong></td><td>Centre</td><td>••••</td><td>—</td><td>—</td></tr>
    <tr><td>6</td><td><strong>Périphérique externe</strong></td><td>Contextuel</td><td>carte</td><td><code>device/{id}</code></td><td>Aide L/E/diag</td></tr>
    <tr><td>7</td><td><a href="#page-demulation"><strong>Émulation</strong></a></td><td>Bas gauche</td><td>puce</td><td><code>emulate</code></td><td>Aide HCE</td></tr>
    <tr><td>8</td><td><a href="#page-parametres"><strong>Paramètres / Mode Hack</strong></a></td><td>Bas droit</td><td>engrenage</td><td><code>settings</code></td><td>Toggle Hack</td></tr>
  </tbody>
</table>

### Périphérique externe — États
<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/5377b745-5e6c-4ecd-a36a-a94304411630" width="110"><br><b>Prêt</b></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/e0c97abc-4887-4c92-983f-e7404aa49a1c" width="110"><br><b>Initialisation</b></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/c8f846d4-c686-4af4-8bc6-af04b2de729a" width="110"><br><b>Erreur</b></td>
  </tr>
  <tr>
    <td valign="top"><ul><li>Pastille : verte</li><li>Actions L/E/diag OK</li></ul></td>
    <td valign="top"><ul><li>Pastille : orange</li><li>Actions bloquées</li></ul></td>
    <td valign="top"><ul><li>Pastille : rouge</li><li>Réessayer + logs</li></ul></td>
  </tr>
</table>

---

<a id="page-dattente-de-scan"></a>
# Page d’attente de scan

<p align="center">
  <img src="https://img.shields.io/badge/Etat-En%20attente%20de%20tag-64748b?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Afficher l’état **pré-scan** : cercle neutre, instruction, bouton **Annuler**.

## Vue d’ensemble
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th><th>Comportement</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="3" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/464174cb-9b22-45c4-b43d-ef78c8693d89" width="240"><br>
        <sub>— Overlay d’attente —</sub>
      </td>
      <td>1</td><td><b>Cercle</b></td><td>Focus</td><td>Statique</td>
    </tr>
    <tr><td>2</td><td><b>“Scannez le tag”</b></td><td>Instruction</td><td>Opacité 100 %</td></tr>
    <tr><td>3</td><td><b>Annuler</b></td><td>Quitter</td><td>Ferme l’overlay</td></tr>
  </tbody>
</table>

---

<a id="page-de-scan-en-cours"></a>
# Page de Scan en cours

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Scan%20en%20cours-f59e0b?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Scanner un **tag NFC/RFID**, feedback visuel/haptique, **logs** temps réel, ouvrir **`tag/{uid}`** en succès.

## Vue d’ensemble
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th><th>Comportement</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="7" valign="top" align="center">
        <img src="https://github.com/user-attachments/assets/d3a2105b-d554-4880-8ddf-9d4eb00bc9ae" width="220"><br>
        <sub>— Aperçu de l’overlay —</sub>
      </td>
      <td>1</td><td><b>Cercle de scan</b></td><td>Focus</td><td>Pulsation</td>
    </tr>
    <tr><td>2</td><td><b>“Laissez le tag en place”</b></td><td>Instruction</td><td>Opacité 60 %</td></tr>
    <tr><td>3</td><td><b>Annuler</b></td><td>Quitter</td><td>Stop écoute</td></tr>
    <tr><td>4</td><td><b>Logs temps réel</b></td><td>Debug</td><td>UID, techno, erreurs</td></tr>
    <tr><td>5</td><td><b>Haptique / Son</b></td><td>Feedback</td><td>Vibes/bip</td></tr>
    <tr><td>6</td><td><b>Timeout / Erreurs</b></td><td>Sécurité</td><td>Message + retry</td></tr>
    <tr><td>7</td><td><b>Succès / Échec</b></td><td>Sortie</td><td><code>tag/{uid}</code> ou fermer</td></tr>
  </tbody>
</table>

---

<a id="page-du-tag"></a>
# Page du Tag

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Tag%20charg%C3%A9-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Copier%20%E2%80%A2%20%C3%89muler%20%E2%80%A2%20Formater%20%E2%80%A2%20%C3%89crire-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Accessibilit%C3%A9-Animations%20r%C3%A9duites%20%E2%80%A2%20Contrastes-6b7280?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Fiche d’un tag scanné : **infos techniques** + **actions rapides**.

## Vue d’ensemble
<table>
  <thead>
    <tr>
      <th></th><th>N°</th><th>Élément</th><th>Emplacement</th><th>Rôle</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="17" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/7136ba76-0fb1-4f9f-aa0c-717ddea58d62" width="260"><br>
        <sub>— Fiche Tag —</sub>
      </td>
      <td>1</td><td>Retour</td><td>Haut gauche</td><td>Navigation</td>
    </tr>
    <tr><td>2</td><td>Historique</td><td>Haut droit</td><td>Trace</td></tr>
    <tr><td>3</td><td>Type du tag</td><td>Haut centre</td><td>Info</td></tr>
    <tr><td>4</td><td>Infos secteurs</td><td>Sous le type</td><td>Info</td></tr>
    <tr><td>5</td><td>UID</td><td>Sous infos</td><td>Identité</td></tr>
    <tr><td>6</td><td>Copier</td><td>Rang 1/4</td><td>Action</td></tr>
    <tr><td>7</td><td>Émuler</td><td>Rang 2/4</td><td>Action</td></tr>
    <tr><td>8</td><td>Formater</td><td>Rang 3/4</td><td>Action</td></tr>
    <tr><td>9</td><td>Écrire</td><td>Rang 4/4</td><td>Action</td></tr>
    <tr><td>10</td><td>Cercle + icône</td><td>Centre</td><td>Visuel</td></tr>
    <tr><td>11</td><td>Cadenas</td><td>Coin HD du cercle</td><td>Sécurité</td></tr>
    <tr><td>12</td><td>Nom du tag</td><td>Sous le cercle</td><td>Info</td></tr>
    <tr><td>13</td><td>Stockage utilisé</td><td>Sous le nom</td><td>Capacité</td></tr>
    <tr><td>14</td><td>Barre de stockage</td><td>Sous #13</td><td>Capacité</td></tr>
    <tr><td>15</td><td>Légende</td><td>Sous la barre</td><td>Capacité</td></tr>
    <tr><td>16</td><td>Plus d’infos</td><td>Pied</td><td>Détails</td></tr>
    <tr><td>17</td><td>Chevron détail</td><td>Sous #16</td><td>Détails</td></tr>
  </tbody>
</table>

### Sécurité (cadenas)
| État | Icône & fond | Badges |
|---|---|---|
| Non sécurisé | Cadenas **ouvert**, fond **vert** | — |
| Sécurisé | Cadenas **fermé**, fond **gris** | **R** lecture · **W** écriture |
| Mot de passe connu | Fond **orange** | Selon protections |

Popup : champs **MDP actuel / nouveau / confirmation**, options **Se souvenir / Lecture / Écriture**, actions **Annuler / Valider**.  
⚠️ Certaines protections sont **irréversibles** selon la techno.

### Stockage & visualisation
- Alternance **bits ↔ blocs ↔ %** (tap).
- Barre segmentée : Système · Sécurité · Données · Libre.

---
<a id="page-de-tag-detail"></a>
# Page de Tag (Détails)

<p align="center">
  <img src="https://img.shields.io/badge/Etat-D%C3%A9tails%20du%20tag-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Interactions-Copie%20%E2%80%A2%20Aide%20%E2%80%A2%20Plein%20%C3%A9cran-0ea5e9?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Vue **détaillée** structurée en catégories repliables. Interactions : **tap** = copie · **long-press (nom)** = aide globale · **long-press (valeur)** = aide contextuelle · **plein écran** (hex/cartes).

## En-tête


## Catégories (repliables)
- **Identification & métadonnées** : Famille/Type/Rév., UID, Fab/Batch/Date.  
- **Protocole & radio** : ATQA/SAK/ISO, anti-collision, frame size.  
- **Mémoire & structure** : Secteurs/Blocs, carte mémoire (plein écran).  
- **NDEF** : TLV, CC, records (URI, Text, MIME…), preview/export.  
- **Sécurité & ACL** : Clés/Password/ACL, états R/W, popup sécurité.  
- **Authenticité & intégrité** : Signatures, compteurs, randoms.  
- **Compteurs & diag** : lectures/écritures récentes, erreurs.  
- **Spécifique famille** : Value blocks (Classic), SUN (NTAG)…  
- **Données brutes** : Hex dump (plein écran, colorisation).  
- **Périphérique externe** : état, firmware, journaux.  
- **Journal de lecture** : timeline, filtres, export.

## Exemple : MIFARE Classic
- Type → copie **MIFARE Classic 1K**.  
- Long-press Type → fiche : secteurs/blocs, clés A/B, access bits, value blocks…  
- Long-press valeur → contexte : *16 secteurs, 64 blocs, S0..S3 par défaut, S15 RO…*

---

<a id="page-demulation"></a>
# Page d’émulation

<p align="center">
  <img src="https://img.shields.io/badge/Etat-%C3%89mulation%20pr%C3%AAte-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Action-ON%20%2F%20OFF-0ea5e9?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Émuler un tag (HCE) à partir d’un contenu défini.

## Vue d’ensemble
<table>
  <thead><tr><th>N°</th><th>Élément</th><th>Rôle</th></tr></thead>
  <tbody>
    <tr><td>1</td><td>Chevron Retour</td><td>Navigation</td></tr>
    <tr><td>2</td><td>Historique</td><td>Logs</td></tr>
    <tr><td>3</td><td>Cercle + Logo</td><td>Visuel d’état (anneau vert pointillé = ON)</td></tr>
    <tr><td>4</td><td>Nom du Tag</td><td>Identification</td></tr>
    <tr><td>5</td><td>Type du Tag</td><td>Caractéristiques</td></tr>
    <tr><td>6</td><td>Information secteur</td><td>Zones/secteurs</td></tr>
    <tr><td>7</td><td>UID</td><td>Identité</td></tr>
    <tr><td>8</td><td>Contenu d’émulation</td><td>Données émulées</td></tr>
  </tbody>
</table>

---

<a id="page-decriture"></a>
# Page d’écriture

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Pr%C3%AAte%20%C3%A0%20%C3%A9crire-f97316?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Ajouter%20%E2%80%A2%20%C3%89crire-ef4444?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Composer le contenu puis **écrire** sur le tag.

## Vue d’ensemble
<table>
  <thead><tr><th>N°</th><th>Élément</th><th>Rôle</th></tr></thead>
  <tbody>
    <tr><td>1</td><td>Résumé</td><td>Contexte/aperçu</td></tr>
    <tr><td>2</td><td>Contenu du tag</td><td>Données à écrire (NDEF/RAW)</td></tr>
    <tr><td>3</td><td>Ajouter une donnée</td><td>Gabarits : URI, Texte, MIME…</td></tr>
    <tr><td>4</td><td>Écrire le badge</td><td>Exécution + feedback + logs</td></tr>
  </tbody>
</table>

---

<a id="page-historique"></a>
# Page D’historique

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Logs%20charg%C3%A9s-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Filtres-Type%20%E2%80%A2%20Date%20%E2%80%A2%20UID-334155?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Consulter **lectures/écritures** récentes, filtrer, rechercher, exporter.

## Liste & filtres
- **Chips** : `type:read` · `type:write` · `uid:XXXX` · `device:external`.  
- **Recherche** (UID, type, texte).  
- **Cartes de log** : heure, action, résultat, UID (tap=copy), techno, durée, erreurs.  
- **Actions** : exporter (CSV/JSON), effacer filtres, partager entrée.

## Détails d’une entrée
- En-tête : action, statut, timestamp.  
- Corps : paramètres radio, NDEF (diff), hexdiff (si écriture), source (téléphone/proxmark), lien **tag/{uid}**.

---

<a id="page-flows"></a>
# Page De Flows

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Workspace%20Flows-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Cr%C3%A9er%20%E2%80%A2%20Dupliquer%20%E2%80%A2%20Activer-0ea5e9?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Gérer les **workflows** : liste, états, activation rapide.

## Liste
| Nom | État | Déclencheur | Dernier run | Actions |
|---|---|---|---|---|
| Flow A | Actif | Scan tag | 12:42 | ▶ Activer · ✎ Éditer · ⧉ Dupliquer |
| Flow B | Inactif | Bouton | — | ▶ Activer · ✎ Éditer · ⧉ Dupliquer |

- Tap = ouvrir l’éditeur.  
- Long-press = aide / aperçu YAML.

---

<a id="page-creation-flows"></a>
# Page de Création de Flows

<p align="center">
  <img src="https://img.shields.io/badge/Mode-Assistant%20%2F%20Avanc%C3%A9-14b8a6?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Créer/éditer un flow via **assistant** (pas-à-pas) ou **éditeur** (avancé).

## Assistant (pas-à-pas)
1. **Déclencheur** : scan, bouton, timer, webhooks.  
2. **Conditions** : type de tag, UID, contenu, appareil.  
3. **Actions** : copier, écrire, émuler, exporter, HTTP, script.  
4. **Résumé** : validation, nommage, **Activer**.

## Éditeur avancé
- Blocs If/Else, mapping des champs, variables (UID, ATQA/SAK, payload).  
- **Test à blanc**, console, versioning & rollback.

---

<a id="page-repertoire"></a>
# Page de Répertoire

<p align="center">
  <img src="https://img.shields.io/badge/Contenu-Tags%20%E2%80%A2%20Profils%20%E2%80%A2%20Mod%C3%A8les-16a34a?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Référentiel : **tags enregistrés**, **modèles NDEF**, **profils d’émulation**.

## Sections
- **Tags enregistrés** : grille/liste, recherche par nom/UID/type, tri date/usage.  
- **Modèles NDEF** : URI, Texte, VCard, Wi-Fi, App… (tap = préremplir écriture).  
- **Profils d’émulation** : UID+payloads sauvegardés (ON/OFF rapide).

---

<a id="page-proxmark"></a>
# Page Proxmark

<p align="center">
  <img src="https://img.shields.io/badge/Appareil-Proxmark%20connect%C3%A9-ef4444?style=for-the-badge">
  <img src="https://img.shields.io/badge/Mode-Lire%20%E2%80%A2%20%C3%89crire%20%E2%80%A2%20Sniffer-ef4444?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Piloter un **Proxmark** : connexion, commandes, scripts, logs.

## Panneaux
- **Connexion** : port, baud, firmware, test.  
- **Console** : exécuter commandes, historique, presets.  
- **Scripts** : lancer/arrêter, paramètres, sortie.  
- **Logs** : temps réel, niveaux (info/debug), export.  
- **Sécurité** : avertissements (risques d’écriture), confirmations.

---

<a id="page-parametres"></a>
# Page de Paramètres

<p align="center">
  <img src="https://img.shields.io/badge/Cat%C3%A9gories-G%C3%A9n%C3%A9ral%20%E2%80%A2%20NFC%20%E2%80%A2%20%C3%89mulation%20%E2%80%A2%20P%C3%A9riph%C3%A9riques%20%E2%80%A2%20Journal-64748b?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Régler l’app : **NFC**, **émulation**, **périphériques**, **journal**, **accessibilité**.

## Rubriques
- **Général** : langue, thème, numérisation auto, mode **Hack** (toggle + snackbar).  
- **NFC** : écoute continue, vibrations/sons, collisions, timeouts.  
- **Émulation (HCE)** : compatibilité, UID dynamique/fixe, profils par défaut.  
- **Périphériques** : gestion, firmware, autorisations.  
- **Journal & télémétrie** : niveau de logs, anonymisation, export auto.  
- **Accessibilité** : réduire animations, contrastes, TalkBack labels.  

---

<p align="center">
  <sub>© Projet NFC/RFID • Wiki UI/UX & interactions • Compatible GitHub Wiki</sub>
</p>

