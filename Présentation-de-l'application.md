<!-- =========================================================
=                     SOMMAIRE GLOBAL (TOC)                  =
========================================================= -->

<p align="center">
  <a href="#accueil-home"><img src="https://img.shields.io/badge/Page-Accueil-16a34a?style=for-the-badge"></a>
  <a href="#page-dattente-de-scan"><img src="https://img.shields.io/badge/Page-Attente%20de%20scan-64748b?style=for-the-badge"></a>
  <a href="#page-de-scan-en-cours"><img src="https://img.shields.io/badge/Page-Scan%20en%20cours-f59e0b?style=for-the-badge"></a>
  <a href="#page-du-tag"><img src="https://img.shields.io/badge/Page-Tag-7c3aed?style=for-the-badge"></a>
  <a href="#page-de-tag-detail"><img src="https://img.shields.io/badge/Page-Tag%20(d%C3%A9tail)-9333ea?style=for-the-badge"></a>
  <a href="#page-demulation"><img src="https://img.shields.io/badge/Page-%C3%89mulation-0ea5e9?style=for-the-badge"></a>
  <a href="#page-decriture"><img src="https://img.shields.io/badge/Page-%C3%89criture-ef4444?style=for-the-badge"></a>
</p>

<details>
  <summary><b>Navigation rapide</b></summary>

- [Accueil (Home)](#accueil-home) → [Vue d’ensemble](#vue-densemble) • [Flows](#1-flows) • [Historique](#2-historique) • [Cercle](#3-cercle-central-scan) • [Texte](#4-texte-scannez-un-tag) • [Points](#5-4-points-animes) • [Périphérique](#6-peripherique-externe) • [Émulation](#7-emulation) • [Paramètres](#8-parametres--mode-hack)
- [Attente de scan](#page-dattente-de-scan) → [Vue d’ensemble](#vue-densemble-attente) • [Cercle](#a1-cercle-attente) • [Texte](#a2-texte-scan) • [Annuler](#a3-annuler)
- [Scan en cours](#page-de-scan-en-cours) → [Vue d’ensemble](#vue-densemble-scan) • [Cercle](#1-cercle-de-scan) • [Laissez le tag](#2-texte-laissez-le-tag-en-place) • [Annuler](#3-bouton-annuler) • [Logs](#4-logs-temps-reel) • [Haptique](#5-haptique--son) • [Timeout](#6-timeout--erreurs) • [Succès/Échec](#7-succes--echec)
- [Page du Tag](#page-du-tag) → Vue d’ensemble • Layout & éléments • Détails des 17 éléments • Sécurité • Stockage • États • A11y • Télémétrie • Critères • Routes • Galerie
- [Page de Tag (Détail)](#page-de-tag-detail) → En-tête • Catégories • Exemple • DoD • Routes • Visuels
- [Page d’émulation](#page-demulation) → Items #1–#8
- [Page d’écriture](#page-decriture) → Items #1–#4
</details>

---

<a id="accueil-home"></a>
# Accueil (Home)

<p align="center">
  <a href="#vue-densemble"><img src="https://img.shields.io/badge/Etat-Listening%20NFC%2FRFID-16a34a?style=for-the-badge"></a>
  <a href="#7-emulation"><img src="https://img.shields.io/badge/Actions-Scan%20•%20Emulate%20•%20Logs-2563eb?style=for-the-badge"></a>
  <a href="#8-parametres--mode-hack"><img src="https://img.shields.io/badge/Mode-Normal%20%7C%20Hack-f97316?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif  
> Point d’entrée de l’application : scanner un tag, accéder à **Flows**, **Historique**, **Tags**, **Émulation**, gérer un **périphérique externe**, ouvrir **Paramètres**.  
> L’écran reste **en écoute NFC/RFID en continu**.

**Sommaire rapide :** [Vue d’ensemble](#vue-densemble) • [Flows](#1-flows) • [Historique](#2-historique) • [Cercle](#3-cercle-central-scan) • [Texte](#4-texte-scannez-un-tag) • [Points](#5-4-points-animes) • [Périphérique](#6-peripherique-externe) • [Émulation](#7-emulation) • [Paramètres](#8-parametres--mode-hack)

---

## <a id="vue-densemble"></a>Vue d’ensemble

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
      <td>1</td><td><a href="#1-flows"><strong>Flows</strong></a></td><td>Haut gauche</td><td>graphe</td><td><code>flows</code></td><td>Aide contextuelle</td>
    </tr>
    <tr><td>2</td><td><a href="#2-historique"><strong>Historique</strong></a></td><td>Haut droit</td><td>horloge</td><td><code>history</code></td><td>Aide contextuelle</td></tr>
    <tr><td>3</td><td><a href="#3-cercle-central-scan"><strong>Cercle central</strong></a></td><td>Centre</td><td>cercle</td><td><code>tags</code></td><td>Aide dirigée</td></tr>
    <tr><td>4</td><td><a href="#4-texte-scannez-un-tag"><strong>Texte “Scannez un Tag”</strong></a></td><td>Centre</td><td>texte</td><td>—</td><td>—</td></tr>
    <tr><td>5</td><td><a href="#5-4-points-animes"><strong>4 points animés</strong></a></td><td>Centre</td><td>••••</td><td>—</td><td>—</td></tr>
    <tr><td>6</td><td><a href="#6-peripherique-externe"><strong>Périphérique externe</strong></a></td><td>Contextuel</td><td>carte</td><td><code>device/{id}</code></td><td>Aide L/E/diag</td></tr>
    <tr><td>7</td><td><a href="#7-emulation"><strong>Émulation</strong></a></td><td>Bas gauche</td><td>puce</td><td><code>emulate</code></td><td>Aide HCE</td></tr>
    <tr><td>8</td><td><a href="#8-parametres--mode-hack"><strong>Paramètres / Mode Hack</strong></a></td><td>Bas droit</td><td>engrenage</td><td><code>settings</code></td><td>Toggle Hack</td></tr>
  </tbody>
</table>

---

## <a id="1-flows"></a>1. Flows
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/c54d2636-ea77-478c-825d-28faebdea256" alt="Flows" width="160"><br><sub>— Gestion des workflows —</sub>
</td>
<td valign="top">
<ul>
  <li>Rôle : gérer les workflows</li>
  <li>Tap : ouvre <code>flows</code></li>
  <li>Appui long : aide contextuelle</li>
  <li>Complétion : lister, créer, éditer, dupliquer, activer</li>
</ul>
<p><i>Astuce :</i> créer un flow vide puis l’activer pour tester un scan.</p>
</td>
</tr></table>

---

## <a id="2-historique"></a>2. Historique
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/7fe00d9f-4217-4966-ad5f-11eea0d676be" alt="Historique" width="120"><br><sub>— Logs récents —</sub>
</td>
<td valign="top">
<ul>
  <li>Rôle : consulter lectures et écritures récentes</li>
  <li>Tap : ouvre <code>history</code></li>
  <li>Appui long : aide et filtres</li>
  <li>Complétion : chronologie filtrable par type, date, tag</li>
</ul>
<p><i>Filtres rapides :</i> <code>type:read</code>, <code>type:write</code>, <code>uid:XXXX</code>.</p>
</td></tr></table>

---

## <a id="3-cercle-central-scan"></a>3. Cercle central (Scan)
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/812f2edc-2238-4cbb-b7ed-b1487819e8b8" alt="Cercle central" width="200"><br><sub>— Interaction principale —</sub>
</td>
<td valign="top">
<ul>
  <li>Rôle : interaction principale</li>
  <li>Tap : ouvre <code>tags</code></li>
  <li>Appui long : aide dirigée vers le bas</li>
  <li>Complétion : animation “respiration”; si tag détecté → popup Scan → <code>tag/{uid}</code></li>
</ul>
<p><i>Gestes :</i> viser la zone NFC. Éviter les coques métalliques.</p>
</td></tr></table>

---

## <a id="4-texte-scannez-un-tag"></a>4. Texte “Scannez un Tag”
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/f7ef9852-338b-4175-9f8b-ba50387be933" alt="Texte Scan" width="200"><br><sub>— Feedback d’état —</sub>
</td>
<td valign="top">
<ul>
  <li>Idle : opacité 100 %</li>
  <li>Scan : opacité 60 %, vibration à l’ouverture de la popup</li>
</ul>
</td></tr></table>

---

## <a id="5-4-points-animes"></a>5. 4 points animés
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/6e0e537e-6e49-4f70-9449-ed0af765224f" alt="Points animés" width="200"><br><sub>— Progression —</sub>
</td>
<td valign="top">
<ul>
  <li>Rôle : feedback de progression</li>
  <li>Comportement : synchronisé avec le cercle; boucle pendant le scan, arrêt ensuite</li>
</ul>
</td></tr></table>

---

## <a id="6-peripherique-externe"></a>6. Périphérique externe
<table>
  <caption><strong>Périphérique externe</strong></caption>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/5377b745-5e6c-4ecd-a36a-a94304411630" alt="Device prêt" width="110"><br><b>Prêt</b></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/e0c97abc-4887-4c92-983f-e7404aa49a1c" alt="Device init" width="110"><br><b>Initialisation</b></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/c8f846d4-c686-4af4-8bc6-af04b2de729a" alt="Device erreur" width="110"><br><b>Erreur</b></td>
  </tr>
  <tr>
    <td valign="top"><ul><li>Pastille : verte</li><li>Actions : L/E/diag disponibles</li><li>Tap : <code>device/{id}</code></li><li>Appui long : aide</li></ul></td>
    <td valign="top"><ul><li>Pastille : orange</li><li>Actions : bloquées jusqu’à prêt</li><li>Conseil : patienter</li></ul></td>
    <td valign="top"><ul><li>Pastille : rouge</li><li>Action : <i>Réessayer</i> + logs</li><li>Appui long : diagnostic</li></ul></td>
  </tr>
</table>

---

## <a id="7-emulation"></a>7. Émulation
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/8ba850e8-9525-4a67-a260-8d61678a06f8" alt="Émulation" width="70"><br><sub>— HCE —</sub>
</td>
<td valign="top">
<ul>
  <li>Rôle : page d’émulation</li>
  <li>Tap : <code>emulate</code></li>
  <li>Long press : aide HCE & limites</li>
  <li>Complétion : démarrer/arrêter, état <code>ON/OFF</code>, UID émulé</li>
</ul>
<p><i>Note HCE :</i> dépend du matériel et des API Android.</p>
</td></tr></table>

---

## <a id="8-parametres--mode-hack"></a>8. Paramètres / Mode Hack
<table>
  <caption><strong>Paramètres</strong></caption>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/76288ad4-9bef-4567-bc78-40dedc49f950" alt="Paramètres" width="90"><br><b>Paramètres</b></td>
    <td><img src="https://github.com/user-attachments/assets/c0c63b07-a0e7-4536-84cb-b180f50b8c09" alt="Mode Hack" width="90"><br><b>Mode Hack</b></td>
  </tr>
  <tr>
    <td valign="top"><ul><li>Tap : <code>settings</code></li><li>Ouvre les réglages : NFC, Émulation, Périphériques, Journal</li></ul></td>
    <td valign="top"><ul><li>Appui long : bascule Hack</li><li>Effets : snackbar, couleur, persistance</li><li>Indicateur : icône Hack active</li></ul></td>
  </tr>
</table>

---

<p align="center">
  <a href="#accueil-home">⬆️ Haut</a> • <a href="#vue-densemble">Résumé</a> • <a href="#7-emulation">Émulation</a>
</p>

---

<a id="page-dattente-de-scan"></a>
# Page d’attente de scan

<p align="center">
  <a href="#vue-densemble-attente"><img src="https://img.shields.io/badge/Etat-En%20attente%20de%20tag-64748b?style=for-the-badge"></a>
  <a href="#a3-annuler"><img src="https://img.shields.io/badge/Actions-Annuler%20•%20Aide-0ea5e9?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif  
> Afficher l’état **pré-scan** : cercle neutre, **instruction**, bouton **Annuler**.

**Sommaire rapide :** [Vue d’ensemble](#vue-densemble-attente) • [Cercle](#a1-cercle-attente) • [Texte](#a2-texte-scan) • [Annuler](#a3-annuler)

---

## <a id="vue-densemble-attente"></a>Vue d’ensemble (Attente)
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th><th>Comportement</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="3" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/464174cb-9b22-45c4-b43d-ef78c8693d89" alt="Attente - Vue d’ensemble" width="240"><br>
        <sub>— Overlay d’attente —</sub>
      </td>
      <td>1</td><td><a href="#a1-cercle-attente"><b>Cercle</b></a></td><td>Focus</td><td>Statique</td>
    </tr>
    <tr><td>2</td><td><a href="#a2-texte-scan"><b>“Scannez le tag”</b></a></td><td>Instruction</td><td>Opacité 100 %</td></tr>
    <tr><td>3</td><td><a href="#a3-annuler"><b>Annuler</b></a></td><td>Quitter</td><td>Fermer overlay</td></tr>
  </tbody>
</table>

---

## <a id="a1-cercle-attente"></a>1. Cercle (attente)
<table><tr>
<td width="220" valign="top">
<img src="https://github.com/user-attachments/assets/fad86e17-b218-44d5-8c93-4dac66a91601" alt="Cercle Central (attente)" width="220"><br><sub>— Cœur de l’overlay —</sub>
</td>
<td valign="top">
<ul><li>Style neutre (pas d’animation)</li><li>Invite visuelle avant lecture</li></ul>
</td></tr></table>

---

## <a id="a2-texte-scan"></a>2. Texte “Scannez le tag”
<table><tr>
<td width="220" valign="top">
<img src="https://github.com/user-attachments/assets/b0af7747-9c16-45dd-a944-dd94879dd6a4" alt="Texte : Scannez le tag" width="300"><br><sub>— Instruction —</sub>
</td>
<td valign="top">
<ul><li>Visibilité : forte (100 %)</li><li>But : guider l’utilisateur</li></ul>
</td></tr></table>

---

## <a id="a3-annuler"></a>3. Bouton Annuler (attente)
<table><tr>
<td width="220" valign="top">
<img src="https://github.com/user-attachments/assets/42fee65e-6217-42f1-9776-c82706273dc1" alt="Bouton Annuler (attente)" width="200"><br><sub>— Quitter l’overlay —</sub>
</td>
<td valign="top">
<ul><li>Ferme l’overlay d’attente</li><li>Retour à l’accueil</li></ul>
</td></tr></table>

---

<p align="center">
  <a href="#page-dattente-de-scan">⬆️ Haut</a> • <a href="#vue-densemble-attente">Résumé</a>
</p>

---

<a id="page-de-scan-en-cours"></a>
# Page de Scan en cours

<p align="center">
  <a href="#vue-densemble-scan"><img src="https://img.shields.io/badge/Etat-Scan%20en%20cours-f59e0b?style=for-the-badge"></a>
  <a href="#3-bouton-annuler"><img src="https://img.shields.io/badge/Actions-Annuler%20•%20Logs%20•%20Aide-2563eb?style=for-the-badge"></a>
  <a href="#7-succes--echec"><img src="https://img.shields.io/badge/Resultat-Succ%C3%A8s%20%7C%20%C3%89chec-f97316?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif  
> Scanner un **tag NFC/RFID**, fournir **feedback visuel/haptique**, afficher **logs temps réel**, ouvrir **`tag/{uid}`** en cas de succès.

**Sommaire rapide :** [Vue d’ensemble](#vue-densemble-scan) • [Cercle](#1-cercle-de-scan) • [Laissez le tag](#2-texte-laissez-le-tag-en-place) • [Annuler](#3-bouton-annuler) • [Logs](#4-logs-temps-reel) • [Haptique/Son](#5-haptique--son) • [Timeout](#6-timeout--erreurs) • [Succès/Échec](#7-succes--echec)

---

## <a id="vue-densemble-scan"></a>Vue d’ensemble (Scan)
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th><th>Comportement</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="7" valign="top" align="center">
        <img src="https://github.com/user-attachments/assets/d3a2105b-d554-4880-8ddf-9d4eb00bc9ae" alt="Overlay de scan - Vue d’ensemble" width="220"><br>
        <sub>— Aperçu de l’overlay —</sub>
      </td>
      <td>1</td><td><a href="#1-cercle-de-scan"><b>Cercle de scan</b></a></td><td>Focus</td><td>Animation “respiration”</td>
    </tr>
    <tr><td>2</td><td><a href="#2-texte-laissez-le-tag-en-place"><b>“Laissez le tag en place”</b></a></td><td>Instruction</td><td>Opacité 60 %</td></tr>
    <tr><td>3</td><td><a href="#3-bouton-annuler"><b>Bouton Annuler</b></a></td><td>Quitter</td><td>Stoppe l’écoute</td></tr>
    <tr><td>4</td><td><a href="#4-logs-temps-reel"><b>Logs temps réel</b></a></td><td>Debug</td><td>UID, techno, erreurs</td></tr>
    <tr><td>5</td><td><a href="#5-haptique--son"><b>Haptique / Son</b></a></td><td>Feedback</td><td>Vibrations/bip</td></tr>
    <tr><td>6</td><td><a href="#6-timeout--erreurs"><b>Timeout / Erreurs</b></a></td><td>Sécurité</td><td>Message + Réessayer</td></tr>
    <tr><td>7</td><td><a href="#7-succes--echec"><b>Succès / Échec</b></a></td><td>Sortie</td><td><code>tag/{uid}</code> ou fermeture</td></tr>
  </tbody>
</table>

---

## <a id="1-cercle-de-scan"></a>1. Cercle de scan
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/d875c8f8-ca24-451f-9fe5-e6900fda82cf" alt="Cercle de chargement (scan)" width="180"><br><sub>— Cœur de l’overlay —</sub>
</td>
<td valign="top">
<ul><li>Zone de focus utilisateur</li><li>Pulsation continue</li><li>Hitbox centrée et large</li></ul>
<p><i>Astuce :</i> aligner le tag à l’antenne.</p>
</td></tr></table>

---

## <a id="2-texte-laissez-le-tag-en-place"></a>2. Texte “Laissez le tag en place”
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/d5f5d006-8c0e-41ee-8027-505e4672f0c9" alt="Texte : Laissez le tag en place" width="200"><br><sub>— Instruction —</sub>
</td>
<td valign="top">
<ul><li>Idle : 100 %</li><li>Scan : 60 % + vibration au lancement</li></ul>
</td></tr></table>

---

## <a id="3-bouton-annuler"></a>3. Bouton Annuler
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/9b8639cc-53d7-4021-937c-33e4361df3e9" alt="Bouton Annuler (scan)" width="220"><br><sub>— Quitter l’overlay —</sub>
</td>
<td valign="top">
<ul><li>Tap : ferme l’overlay et stoppe l’écoute</li><li>Raccourci : bouton retour Android</li></ul>
</td></tr></table>

---

## <a id="4-logs-temps-reel"></a>4. Logs temps réel
<table><tr>
<td width="200" valign="top">
<img src="https://github.com/user-attachments/assets/9db8c56a-3834-4900-9f68-798207588518" alt="Logs temps réel" width="220"><br><sub>— Zone debug —</sub>
</td>
<td valign="top">
<ul><li>UID, type, ATQA/SAK, résultat</li><li>Niveau : normal ou verbeux (Mode Hack)</li></ul>
<p><i>Astuce :</i> copier l’UID depuis les logs pour les tests.</p>
</td></tr></table>

---

## <a id="5-haptique--son"></a>5. Haptique / Son
<ul>
  <li>Start : courte vibration</li>
  <li>Succès : vibration + bip optionnel</li>
  <li>Échec : vibration courte</li>
</ul>

---

## <a id="6-timeout--erreurs"></a>6. Timeout / Erreurs
<ul>
  <li>Timeout : “Aucun tag détecté” + <i>Réessayer</i></li>
  <li>Collision / erreur I/O : affiche le code et propose diagnostic</li>
</ul>

---

## <a id="7-succes--echec"></a>7. Succès / Échec
<ul>
  <li><b>Succès :</b> navigation vers <code>tag/{uid}</code></li>
  <li><b>Échec :</b> rester sur l’overlay et proposer <i>Réessayer</i> / <i>Fermer</i></li>
</ul>

---

<p align="center">
  <a href="#page-de-scan-en-cours">⬆️ Haut</a> • <a href="#vue-densemble-scan">Résumé</a> • <a href="#3-bouton-annuler">Annuler</a>
</p>

---

<a id="page-du-tag"></a>
# Page du Tag

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Tag%20charg%C3%A9-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Copier%20%E2%80%A2%20%C3%89muler%20%E2%80%A2%20Formater%20%E2%80%A2%20%C3%89crire-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Accessibilit%C3%A9-Animations%20r%C3%A9duites%20%E2%80%A2%20Contrastes-6b7280?style=for-the-badge">
</p>

<sub>Tom Bigot edited this page last week · 1 revision</sub>

> ### 🎯 Objectif  
> Page centrée sur un tag scanné : **infos techniques** + **actions rapides** (copier, émuler, formater, écrire) + **navigation** (historique, liste, détail).  
> Respecte les préférences d’**accessibilité** (réduction d’animations, contrastes).

> **Important :** cette page comporte **17 éléments interactifs**.

**Sommaire local :** [Vue d’ensemble](#tag-vue) • [Layout & éléments](#page-du-tag-layout) • [Détails des 17 éléments](#details-17) • [Sécurité](#tag-security) • [Stockage](#tag-storage) • [États](#tag-states) • [A11y](#tag-a11y) • [Télémétrie](#tag-telemetry) • [Critères](#tag-acceptance) • [Routes](#tag-routes) • [Galerie](#tag-gallery)

---

## <a id="tag-vue"></a>🗺️ Vue d’ensemble (visuel + numérotation)

<table>
  <thead>
    <tr>
      <th></th><th>N°</th><th>Élément</th><th>Emplacement</th><th>Rôle</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="17" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/7136ba76-0fb1-4f9f-aa0c-717ddea58d62" alt="Tag - Vue d’ensemble" width="260"><br>
        <sub>— Fiche Tag —</sub>
      </td>
      <td>1</td><td><b>Retour</b></td><td>Haut gauche</td><td>Navigation</td>
    </tr>
    <tr><td>2</td><td><b>Historique</b></td><td>Haut droit</td><td>Trace</td></tr>
    <tr><td>3</td><td><b>Type du tag</b></td><td>Haut centre</td><td>Info</td></tr>
    <tr><td>4</td><td><b>Infos secteurs</b></td><td>Sous le type</td><td>Info</td></tr>
    <tr><td>5</td><td><b>UID</b></td><td>Sous infos</td><td>Identité</td></tr>
    <tr><td>6</td><td><b>Copier</b></td><td>Rang 1/4 (gauche)</td><td>Action</td></tr>
    <tr><td>7</td><td><b>Émuler</b></td><td>Rang 2/4 (gauche)</td><td>Action</td></tr>
    <tr><td>8</td><td><b>Formater</b></td><td>Rang 3/4 (droite)</td><td>Action</td></tr>
    <tr><td>9</td><td><b>Écrire</b></td><td>Rang 4/4 (droite)</td><td>Action</td></tr>
    <tr><td>10</td><td><b>Cercle + icône</b></td><td>Centre</td><td>Visuel</td></tr>
    <tr><td>11</td><td><b>Cadenas</b></td><td>Coin HD du cercle</td><td>Sécurité</td></tr>
    <tr><td>12</td><td><b>Nom du tag</b></td><td>Sous le cercle</td><td>Info</td></tr>
    <tr><td>13</td><td><b>Stockage utilisé</b></td><td>Sous le nom</td><td>Capacité</td></tr>
    <tr><td>14</td><td><b>Barre de stockage</b></td><td>Sous #13</td><td>Capacité</td></tr>
    <tr><td>15</td><td><b>Légende</b></td><td>Sous la barre</td><td>Capacité</td></tr>
    <tr><td>16</td><td><b>Plus d’infos</b></td><td>Pied de page</td><td>Détails</td></tr>
    <tr><td>17</td><td><b>Chevron détail</b></td><td>Sous #16</td><td>Détails</td></tr>
  </tbody>
</table>

**Zones :**  
**Haut** — Retour · Historique · Type · Infos secteurs · UID  
**Centre** — Cercle + icône (custom) + Cadenas (sécurité)  
**Bas** — Nom · Stockage utilisé · Barre + Légende · Plus d’infos → Chevron (détail)

---

## <a id="page-du-tag-layout"></a>🎛️ Layout & éléments — Résumé express

<table>
  <thead>
    <tr>
      <th>#</th><th>Élément</th><th>Icône/Visuel</th><th>Tap (court)</th><th>Long-press (aide)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>Retour</td><td>Cheron ◀</td><td>Accueil</td><td>—</td></tr>
    <tr><td>2</td><td>Historique</td><td>Horloge</td><td><code>history</code></td><td>Infobulle (bas)</td></tr>
    <tr><td>3</td><td>Type du tag</td><td>Libellé type</td><td>Copie du type</td><td>Aide “type”</td></tr>
    <tr><td>4</td><td>Infos secteurs</td><td>#secteurs/#blocs</td><td>Copie</td><td>Structure & cas</td></tr>
    <tr><td>5</td><td>UID</td><td>UID formaté</td><td>Copie UID</td><td>“Qu’est-ce qu’un UID ?”</td></tr>
    <tr><td>6</td><td>Copier</td><td>Icône copie</td><td>Attente de scan (clone)</td><td>Limites</td></tr>
    <tr><td>7</td><td>Émuler</td><td>Puce</td><td>ON/OFF émulation</td><td>HCE & limites</td></tr>
    <tr><td>8</td><td>Formater</td><td>Gomme/Disque</td><td>Attente + confirmation</td><td>Portée/Risques</td></tr>
    <tr><td>9</td><td>Écrire</td><td>Stylo</td><td>Page d’écriture</td><td>Gabarits/Encodage</td></tr>
    <tr><td>10</td><td>Cercle + icône</td><td>Antenne NFC</td><td>Liste des tags</td><td>Picker d’icônes</td></tr>
    <tr><td>11</td><td>Cadenas</td><td>R/W + couleurs</td><td>Popup sécurité</td><td>Protections</td></tr>
    <tr><td>12</td><td>Nom du tag</td><td>Texte</td><td>Copie</td><td>Renommer</td></tr>
    <tr><td>13</td><td>Stockage utilisé</td><td>utilisé/total</td><td>Bits↔Blocs↔%</td><td>Unités</td></tr>
    <tr><td>14</td><td>Barre de stockage</td><td>Segments colorés</td><td>Détail/Simplifier</td><td>Vue brute</td></tr>
    <tr><td>15</td><td>Légende</td><td>Pastilles</td><td>Affiche %</td><td>Glossaire</td></tr>
    <tr><td>16</td><td>Plus d’infos</td><td>Lien</td><td>Scroll vers détail</td><td>—</td></tr>
    <tr><td>17</td><td>Chevron détail</td><td>Chevron ▼</td><td>Scroll vers détail</td><td>—</td></tr>
  </tbody>
</table>

---

## <a id="details-17"></a>🧩 Détails des 17 éléments

1. **Retour** — Chevron ◀ → Accueil  
2. **Historique** — Tap : `history` · Long-press : info-bulle bas  
3. **Type du tag** — Tap : copie · Long-press : fiche “type”  
4. **Infos secteurs** — Tap : copie · Long-press : secteurs/blocs + spécificités du tag  
5. **UID** — Tap : copie · Long-press : rôle/limites de l’UID  
6. **Copier le tag** — Tap : écran d’attente (présenter le tag cible) · Long-press : copiable selon techno/ACL/clefs  
7. **Émuler le tag** — Tap : ON/OFF (anneau animé) · Long-press : HCE & compatibilités  
8. **Formater le tag** — Tap : attente + confirmation · Long-press : portée (NDEF, blocs, clefs)  
9. **Écrire sur le tag** — Tap : page d’écriture (NDEF/RAW) · Long-press : gabarits, encodage, preview  
10. **Cercle + icône** — Tap : liste des tags · Long-press : sélecteur d’icônes  
11. **Cadenas (sécurité)** — Voir **Sécurité** (états, badges R/W, popup)  
12. **Nom du tag** — Par défaut : *Type + numéro* (ex. “NTAG215 #0042”) · Tap : copie · Long-press : renommer  
13. **Stockage utilisé** — Tap : alterne *bits ↔ blocs ↔ %* · Long-press : aide unités  
14. **Barre de stockage** — Segments : Système (🟧), Sécurité (🟥), Données (🟦), Libre (⬜) · Tap : +/- détail · Long-press : vue brute blocs/secteurs  
15. **Légende** — Tap : affiche les % · Long-press : glossaire (NDEF, TLV, ACL, keys…)  
16. **Plus d’informations** — Tap : scroll vers la section de détail  
17. **Chevron vers détail** — Tap : scroll vers la section de détail  

> **Note :** Émulation **ON** → anneau **vert pointillé** autour du cercle. Tap à nouveau → **OFF**.

---

## <a id="tag-security"></a>🔐 Sécurité (cadenas)

**États visuels**

| État                | Icône & fond                 | Badges latéraux                               |
|---------------------|------------------------------|-----------------------------------------------|
| Non sécurisé        | Cadenas **ouvert**, fond **vert** | —                                         |
| Sécurisé            | Cadenas **fermé**, fond **gris**  | **R** = lecture protégée · **W** = écriture protégée |
| Mot de passe connu  | Fond **orange**              | Selon protections                             |

**Popup “Sécurité” (tap)**  
- **Champs :** Mot de passe actuel (si verrouillé), Nouveau, Confirmation  
- **Options :** Se souvenir, Lecture, Écriture  
- **Actions :** Annuler, Valider  

> ⚠️ **Warning** — Certaines protections sont **irréversibles** selon la techno. Demander une **confirmation explicite**.

---

## <a id="tag-storage"></a>💾 Stockage & visualisation
- **Stockage utilisé :** alterne **bits**, **blocs**, **%**.  
- **Barre segmentée (ex.) :** Système ~15 % · Sécurité ~25 % · Données ~30 % · Libre = reste.  
- **Légende :** pastilles + % (optionnels).

---

## <a id="tag-states"></a>🔀 États & événements (exemples)
- `tag_open` → hydrate UI (type, UID, mémoire, sécurité).  
- `copy_requested` / `copy_completed`.  
- `emulation_on` / `emulation_off` (anneau vert animé).  
- `format_requested` / `format_completed` (double confirm).  
- `write_open`.  
- `security_open` / `security_applied`.  
- `name_changed`, `unit_toggled(bits|blocks|percent)`, `legend_percent_shown`.

---

## <a id="tag-a11y"></a>♿ Accessibilité & feedback
- **Haptique :** copies, ON/OFF émulation, validation sécurité.  
- **TalkBack :** `contentDescription` complets (ex. “Sécurité : écriture protégée, mot de passe connu”).  
- **Réduction d’animations :** option pour désactiver rotation/halo.  
- **Contrastes :** pastilles/segments ≥ **AA**.

---

## <a id="tag-telemetry"></a>📈 Télémétrie
`tag_open`, `copy_requested`, `copy_completed`, `emulation_on`, `emulation_off`,  
`format_requested`, `format_completed`, `write_open`, `security_open`, `security_applied`,  
`name_changed`, `unit_toggled(bits|blocks|percent)`, `legend_percent_shown`.

---

## <a id="tag-acceptance"></a>✅ Critères d’acceptation
- Retour → Accueil ; Historique → `history`.  
- Type / Secteurs / UID / Nom : tap = **copie**, long-press = **aide** (ou **renommer** pour Nom).  
- Copier / Émuler / Formater / Écrire : tap = **action**, long-press = **aide**.  
- Émulation : **anneau vert animé** ON/OFF conforme.  
- Cadenas : états (vert/gris/orange) + badges R/W ; popup complète.  
- Stockage : unités OK ; barre segmentée + légende avec %.  
- Plus d’infos / Chevron : scroll vers **Détail**.  
- Accessibilité : labels TalkBack, contrastes, retours haptiques.

---

## <a id="tag-routes"></a>🔗 Routes
- **home**  
- **history**  
- **tags** (liste)  
- **tag/{uid}** (cette page)  
- **copy_wait**  
- **format_wait**  
- **write**

---

## <a id="tag-gallery"></a>🖼️ Galerie — éléments (visuels)

| # | Élément | Visuel |
|---|---|---|
| 1 | Chevron Retour | <img src="https://github.com/user-attachments/assets/63e62d69-ca33-4791-b759-24d755dd899a" width="90"> |
| 2 | Historique | <img src="https://github.com/user-attachments/assets/0d70455a-062b-4eed-a3e4-cd764f2e887e" width="90"> |
| 3 | Type du Tag | <img src="https://github.com/user-attachments/assets/5255f4a7-4106-44ef-bb18-fb9f68aed6da" width="420"> |
| 4 | Information secteur | <img src="https://github.com/user-attachments/assets/282e19a7-9f8e-48f2-bab6-6191a22e80cd" width="320"> |
| 5 | UID | <img src="https://github.com/user-attachments/assets/00179080-82a9-4089-b7f7-d5861905c001" width="280"> |
| 6 | Bouton Copier | <img src="https://github.com/user-attachments/assets/e688c838-0ec1-464a-a3d8-de97e3320d54" width="160"> |
| 7 | Bouton Émulation | <img src="https://github.com/user-attachments/assets/a7fab743-7e52-4e36-9ab7-fe1104f06b24" width="160"> |
| 8 | Bouton Formatage | <img src="https://github.com/user-attachments/assets/347f4d5c-23e7-4040-9071-aeec6a2d784c" width="160"> |
| 9 | Bouton Écrire | <img src="https://github.com/user-attachments/assets/1f795937-49a0-4da8-9761-3a416b4f4966" width="160"> |
| 10 | Cadenas | <img src="https://github.com/user-attachments/assets/75d0001b-60b2-4669-8f5c-9b35df414607" width="110"> |
| 11 | Cercle + Logo | <img src="https://github.com/user-attachments/assets/2070fb4f-a37b-4aaa-8c34-c002cf64e014" width="240"> |
| 12 | Nom du Tag | <img src="https://github.com/user-attachments/assets/f41b3191-17da-4a70-bf52-9fc6bb8aba5c" width="340"> |
| 13 | Stockage utilisé | <img src="https://github.com/user-attachments/assets/5546b1e9-8797-48e4-aceb-44f00d3133bd" width="280"> |
| 14 | Barre de Stockage | <img src="https://github.com/user-attachments/assets/ffeaf573-56f2-42cd-8f8e-a9c85bcece8e" width="500"> |
| 15 | Légende | <img src="https://github.com/user-attachments/assets/8af21b08-d58a-4084-897d-6261fc953173" width="440"> |
| 16 | Plus d’informations | <img src="https://github.com/user-attachments/assets/a17c68cc-dbd8-46ab-8c0b-586c1b6bdf31" width="360"> |
| 17 | Chevron détail | <img src="https://github.com/user-attachments/assets/9188366b-a9c1-42bc-bd5f-474b483e069f" width="100"> |

<p align="right"><a href="#page-du-tag">⬆️ Haut de la section</a></p>

---

<a id="page-de-tag-detail"></a>
# Page de Tag (Détails)

<p align="center">
  <img src="https://img.shields.io/badge/Etat-D%C3%A9tails%20du%20tag-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Interactions-Copie%20%E2%80%A2%20Aide%20%E2%80%A2%20Plein%20%C3%A9cran-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Accessibilit%C3%A9-TalkBack%20%E2%80%A2%20Animations%20r%C3%A9duites-6b7280?style=for-the-badge">
</p>

<sub>Tom Bigot edited this page last week · 1 revision</sub>

> ### 🎯 Objectif  
> Vue **détaillée** et **structurée par catégories** (toutes repliables).  
> Interactions universelles : **tap** sur une valeur = **copie** · **appui long** sur nom = **aide globale** · **appui long** sur valeur = **aide contextuelle** · **Plein écran** (hex dump / cartes) si disponible.

**Sommaire local :** [En-tête](#details-header) • [Catégories repliables](#details-categories) • [Exemple MIFARE Classic](#details-mifare) • [Critères DoD](#details-acceptance) • [Routes](#details-routes) • [Visuels](#details-gallery)


- Icône : configurable depuis la page **Tag**.  
- Nom : par défaut *Type + numéro* (ex. **NTAG215 #0042**).  
- Stockage : chiffres lisibles + **barre** dans *Mémoire & structure*.

---

<a id="details-categories"></a>
## 📚 Catégories de détails (toutes repliables)

> Rappel : **Tap** = copie • **Long-press (nom)** = aide globale • **Long-press (valeur)** = aide contextuelle

<details open>
  <summary><b>Identification & métadonnées</b></summary>
  <ul>
    <li>Famille / Type / Révision — <i>(tap pour copier, long-press pour aide “type”)</i></li>
    <li>UID (formaté) — <i>(tap = copier, long-press = rôle/limites)</i></li>
    <li>Fab / Batch / Date (si dispo)</li>
  </ul>
</details>

<details>
  <summary><b>Protocole & paramètres radio</b></summary>
  <ul>
    <li>ATQA / SAK / ISO — débit, frame size</li>
    <li>Anti-collision, cascade levels</li>
  </ul>
</details>

<details>
  <summary><b>Mémoire & structure</b></summary>
  <ul>
    <li>Secteurs / Blocs / B/bloc — <i>(tap = copier, long-press = structure)</i></li>
    <li>Carte mémoire — <i>(Plein écran)</i></li>
  </ul>
</details>

<details>
  <summary><b>NDEF (si présent)</b></summary>
  <ul>
    <li>TLV, CC, records (URI, Text, MIME…)</li>
    <li>Preview & export</li>
  </ul>
</details>

<details>
  <summary><b>Sécurité & contrôle d’accès</b></summary>
  <ul>
    <li>Clés / Password / ACL — états R/W</li>
    <li>Popup sécurité — <i>(Valider/Annuler)</i></li>
  </ul>
</details>

<details>
  <summary><b>Authenticité & intégrité</b></summary>
  <ul>
    <li>Signatures / Compteurs / Randoms</li>
  </ul>
</details>

<details>
  <summary><b>Compteurs & diagnostics</b></summary>
  <ul>
    <li>Lecture/Écriture récentes, erreurs</li>
  </ul>
</details>

<details>
  <summary><b>Spécifique par famille</b></summary>
  <ul>
    <li>Ex. Value blocks (Classic), SUN (NTAG)</li>
  </ul>
</details>

<details>
  <summary><b>Données brutes (plein écran)</b></summary>
  <ul>
    <li>Hex dump — <i>(Plein écran)</i></li>
    <li>Colorisation : Système / Sécurité / Données / Libre</li>
  </ul>
</details>

<details>
  <summary><b>Périphérique externe (si connecté)</b></summary>
  <ul>
    <li>État, firmware, journaux</li>
  </ul>
</details>

<details>
  <summary><b>Journal de lecture (optionnel)</b></summary>
  <ul>
    <li>Timeline, filtres, export</li>
  </ul>
</details>

---

<a id="details-mifare"></a>
## 🧪 Exemple d’interactions : MIFARE Classic

- Tap sur **Type** → copie **MIFARE Classic 1K**.  
- Appui long sur **Type** → fiche “Qu’est-ce qu’un MIFARE Classic ?” (sectors/blocs, clés A/B, access bits, value blocks…).  
- Appui long sur la **valeur** “MIFARE Classic 1K” → contexte : *16 secteurs, 64 blocs, keys par défaut S0..S3, blocs RO sur S15*.

---

<a id="details-acceptance"></a>
## ✅ Critères d’acceptation (DoD)
- En-tête : **icône** (gauche), **nom** (droite, tap=copy, long-press=rename), **stockage** (tap=unités).  
- Sections **repliables** et mémorisables (optionnel).  
- Tap sur **valeurs** = copie ; appui long sur **noms** = aide globale ; appui long sur **valeurs** = aide contextuelle.  
- Données brutes & cartes mémoire : **plein écran**.  
- Champs **spécifiques** par famille affichés si pertinents.  
- Accessibilité : TalkBack complet, contrastes OK, animations réduites si demandé.

---

<a id="details-routes"></a>
## 🔗 Routes
- **tag/{uid}/details** (cette page)  
- **tag/{uid}/raw** (plein écran : hexdump / map)  
- **help/{topic}** (aide globale)  
- **help/{topic}?ctx={uid}** (aide contextuelle)

---

<a id="details-gallery"></a>
## 🖼️ Visuels (Détails)

| Élément | Visuel |
|---|---|
| Résumé badge | <img src="https://github.com/user-attachments/assets/917bd0a0-6a04-4b04-a987-2bfd1759fd17" width="260"> |
| Catégorie (header) | <img src="https://github.com/user-attachments/assets/a254a8d7-2085-4b4b-aae6-0d7a747ded4d" width="560"> |
| Information du badge | <img src="https://github.com/user-attachments/assets/69aa9489-8b1d-4d23-bed4-6e9ae6cde57d" width="560"> |

<p align="right"><a href="#page-de-tag-detail">⬆️ Haut de la section</a></p>

---

<a id="page-demulation"></a>
# Page d’émulation

<p align="center">
  <img src="https://img.shields.io/badge/Etat-%C3%89mulation%20pr%C3%AAte-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Action-D%C3%A9marrer%20/%20Arr%C3%AAter-0ea5e9?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Émuler un tag (HCE) à partir d’un contenu défini.

**Sommaire rapide :** [Vue d’ensemble](#emu-vue) • (1) Retour • (2) Historique • (3) Cercle+Logo • (4) Nom • (5) Type • (6) Secteur • (7) UID • (8) Contenu

---

## <a id="emu-vue"></a>Vue d’ensemble
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="8" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/b25e9613-3c16-408f-97ac-aacbf5e3e7c9" alt="Émulation - Vue d’ensemble" width="260"><br>
        <sub>— Écran d’émulation —</sub>
      </td>
      <td>1</td><td>Chevron Retour</td><td>Navigation</td>
    </tr>
    <tr><td>2</td><td>Historique</td><td>Accès aux logs</td></tr>
    <tr><td>3</td><td>Cercle + Logo</td><td>Visuel d’état</td></tr>
    <tr><td>4</td><td>Nom du Tag</td><td>Identification</td></tr>
    <tr><td>5</td><td>Type du Tag</td><td>Caractéristiques</td></tr>
    <tr><td>6</td><td>Information secteur</td><td>Zones/secteurs</td></tr>
    <tr><td>7</td><td>UID</td><td>Identité</td></tr>
    <tr><td>8</td><td>Contenu d’émulation</td><td>Données émulées</td></tr>
  </tbody>
</table>

### 1. Chevron Retour
<img src="https://github.com/user-attachments/assets/63e62d69-ca33-4791-b759-24d755dd899a" alt="Retour" width="90">

### 2. Historique
<img src="https://github.com/user-attachments/assets/0d70455a-062b-4eed-a3e4-cd764f2e887e" alt="Historique" width="90">

### 3. Cercle Central + Logo
<img src="https://github.com/user-attachments/assets/2070fb4f-a37b-4aaa-8c34-c002cf64e014" alt="Cercle + Logo" width="260">

### 4. Nom du Tag
<img src="https://github.com/user-attachments/assets/f41b3191-17da-4a70-bf52-9fc6bb8aba5c" alt="Nom du tag" width="360">

### 5. Type du Tag
<img src="https://github.com/user-attachments/assets/5255f4a7-4106-44ef-bb18-fb9f68aed6da" alt="Type du tag" width="520">

### 6. Information secteur
<img src="https://github.com/user-attachments/assets/282e19a7-9f8e-48f2-bab6-6191a22e80cd" alt="Information secteur" width="380">

### 7. UID
<img src="https://github.com/user-attachments/assets/00179080-82a9-4089-b7f7-d5861905c001" alt="UID du tag" width="320">

### 8. Contenu d’émulation
<img src="https://github.com/user-attachments/assets/056e5490-11de-42e8-98dc-0a3cc048f76a" alt="Contenu d’émulation" width="680">

---

<p align="center">
  <a href="#page-demulation">⬆️ Haut</a> • <a href="#emu-vue">Résumé</a>
</p>

---

<a id="page-decriture"></a>
# Page d’écriture

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Pr%C3%AAte%20%C3%A0%20%C3%A9crire-f97316?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Ajouter%20%7C%20%C3%89crire-ef4444?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Composer le contenu puis **écrire** sur le tag.

**Sommaire rapide :** [Vue d’ensemble](#write-vue) • (1) Résumé • (2) Contenu • (3) Ajouter une donnée • (4) Écrire le badge

---

## <a id="write-vue"></a>Vue d’ensemble
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="4" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/7bbe91fa-a1b1-4626-9656-549dd3d3179e" alt="Page d’écriture - Vue d’ensemble" width="260"><br>
        <sub>— Écrire sur le tag —</sub>
      </td>
      <td>1</td><td>Résumé</td><td>Contexte/aperçu</td>
    </tr>
    <tr><td>2</td><td>Contenu du tag</td><td>Données à écrire</td></tr>
    <tr><td>3</td><td>Ajouter une donnée</td><td>Nouveau champ</td></tr>
    <tr><td>4</td><td>Écrire le badge</td><td>Action d’écriture</td></tr>
  </tbody>
</table>

### 1. Résumé
<img src="https://github.com/user-attachments/assets/917bd0a0-6a04-4b04-a987-2bfd1759fd17" alt="Résumé" width="260">

### 2. Contenu du tag
<img src="https://github.com/user-attachments/assets/056e5490-11de-42e8-98dc-0a3cc048f76a" alt="Contenu du tag" width="680">

### 3. Ajouter une donnée
<img src="https://github.com/user-attachments/assets/c84902ed-f05d-4beb-bc24-2d2282b90c39" alt="Ajouter une donnée" width="680">

### 4. Écrire le badge
<img src="https://github.com/user-attachments/assets/569b8b23-6d73-416e-8f8e-1ba7354ba12f" alt="Écrire le badge" width="280">

---

<p align="center">
  <a href="#page-decriture">⬆️ Haut</a> • <a href="#write-vue">Résumé</a>
</p>

---

## 🗺️ Vue d’ensemble
<table>
  <tr>
    <td valign="top" width="280" align="center">
      <img src="https://github.com/user-attachments/assets/d3f4f1e5-e632-4e20-b4d7-e05bc44ed4c2" alt="Page Détails - Vue d’ensemble" width="260"><br>
      <sub>— Détails du Tag —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Haut :</b> icône • nom • stockage (tap = unités)</li>
        <li><b>Centre :</b> sections repliables (mémoire, NDEF, sécurité…)</li>
        <li><b>Bas :</b> données brutes (plein écran), périphérique, journal</li>
      </ul>
    </td>
  </tr>
</table>

---

<a id="details-header"></a>
## 🧱 En-tête (icône, nom, stockage)



<a id="page-demulation"></a>
# Page d’émulation

<p align="center">
  <img src="https://img.shields.io/badge/Etat-%C3%89mulation%20pr%C3%AAte-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Action-D%C3%A9marrer%20/%20Arr%C3%AAter-0ea5e9?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Émuler un tag (HCE) à partir d’un contenu défini.

**Sommaire rapide :** [Vue d’ensemble](#emu-vue) • (1) Retour • (2) Historique • (3) Cercle+Logo • (4) Nom • (5) Type • (6) Secteur • (7) UID • (8) Contenu

---

## <a id="emu-vue"></a>Vue d’ensemble
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="8" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/b25e9613-3c16-408f-97ac-aacbf5e3e7c9" alt="Émulation - Vue d’ensemble" width="260"><br>
        <sub>— Écran d’émulation —</sub>
      </td>
      <td>1</td><td>Chevron Retour</td><td>Navigation</td>
    </tr>
    <tr><td>2</td><td>Historique</td><td>Accès aux logs</td></tr>
    <tr><td>3</td><td>Cercle + Logo</td><td>Visuel d’état</td></tr>
    <tr><td>4</td><td>Nom du Tag</td><td>Identification</td></tr>
    <tr><td>5</td><td>Type du Tag</td><td>Caractéristiques</td></tr>
    <tr><td>6</td><td>Information secteur</td><td>Zones/secteurs</td></tr>
    <tr><td>7</td><td>UID</td><td>Identité</td></tr>
    <tr><td>8</td><td>Contenu d’émulation</td><td>Données émulées</td></tr>
  </tbody>
</table>

### 1. Chevron Retour
<img src="https://github.com/user-attachments/assets/63e62d69-ca33-4791-b759-24d755dd899a" alt="Retour" width="90">

### 2. Historique
<img src="https://github.com/user-attachments/assets/0d70455a-062b-4eed-a3e4-cd764f2e887e" alt="Historique" width="90">

### 3. Cercle Central + Logo
<img src="https://github.com/user-attachments/assets/2070fb4f-a37b-4aaa-8c34-c002cf64e014" alt="Cercle + Logo" width="260">

### 4. Nom du Tag
<img src="https://github.com/user-attachments/assets/f41b3191-17da-4a70-bf52-9fc6bb8aba5c" alt="Nom du tag" width="360">

### 5. Type du Tag
<img src="https://github.com/user-attachments/assets/5255f4a7-4106-44ef-bb18-fb9f68aed6da" alt="Type du tag" width="520">

### 6. Information secteur
<img src="https://github.com/user-attachments/assets/282e19a7-9f8e-48f2-bab6-6191a22e80cd" alt="Information secteur" width="380">

### 7. UID
<img src="https://github.com/user-attachments/assets/00179080-82a9-4089-b7f7-d5861905c001" alt="UID du tag" width="320">

### 8. Contenu d’émulation
<img src="https://github.com/user-attachments/assets/056e5490-11de-42e8-98dc-0a3cc048f76a" alt="Contenu d’émulation" width="680">

---

<p align="center">
  <a href="#page-demulation">⬆️ Haut</a> • <a href="#emu-vue">Résumé</a>
</p>

---

<a id="page-decriture"></a>
# Page d’écriture

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Pr%C3%AAte%20%C3%A0%20%C3%A9crire-f97316?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Ajouter%20%7C%20%C3%89crire-ef4444?style=for-the-badge">
</p>

> ### 🎯 Objectif  
> Composer le contenu puis **écrire** sur le tag.

**Sommaire rapide :** [Vue d’ensemble](#write-vue) • (1) Résumé • (2) Contenu • (3) Ajouter une donnée • (4) Écrire le badge

---

## <a id="write-vue"></a>Vue d’ensemble
<table>
  <thead><tr><th></th><th>N°</th><th>Élément</th><th>Rôle</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="4" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/7bbe91fa-a1b1-4626-9656-549dd3d3179e" alt="Page d’écriture - Vue d’ensemble" width="260"><br>
        <sub>— Écrire sur le tag —</sub>
      </td>
      <td>1</td><td>Résumé</td><td>Contexte/aperçu</td>
    </tr>
    <tr><td>2</td><td>Contenu du tag</td><td>Données à écrire</td></tr>
    <tr><td>3</td><td>Ajouter une donnée</td><td>Nouveau champ</td></tr>
    <tr><td>4</td><td>Écrire le badge</td><td>Action d’écriture</td></tr>
  </tbody>
</table>

### 1. Résumé
<img src="https://github.com/user-attachments/assets/917bd0a0-6a04-4b04-a987-2bfd1759fd17" alt="Résumé" width="260">

### 2. Contenu du tag
<img src="https://github.com/user-attachments/assets/056e5490-11de-42e8-98dc-0a3cc048f76a" alt="Contenu du tag" width="680">

### 3. Ajouter une donnée
<img src="https://github.com/user-attachments/assets/c84902ed-f05d-4beb-bc24-2d2282b90c39" alt="Ajouter une donnée" width="680">

### 4. Écrire le badge
<img src="https://github.com/user-attachments/assets/569b8b23-6d73-416e-8f8e-1ba7354ba12f" alt="Écrire le badge" width="280">

---

<p align="center">
  <a href="#page-decriture">⬆️ Haut</a> • <a href="#write-vue">Résumé</a>
</p>
