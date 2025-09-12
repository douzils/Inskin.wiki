# Accueil (Home)

<p align="center">
  <a href="#vue-densemble"><img src="https://img.shields.io/badge/Etat-Listening%20NFC%2FRFID-brightgreen?style=for-the-badge"></a>
  <a href="#7-émulation"><img src="https://img.shields.io/badge/Actions-Scan%20•%20Emulate%20•%20Logs-blue?style=for-the-badge"></a>
  <a href="#8-paramètres--mode-hack"><img src="https://img.shields.io/badge/Mode-Normal%20%7C%20Hack-orange?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif
> Point d’entrée de l’application. Scanner un tag, accéder à **Flows**, **Historique**, **Tags**, **Émulation**, gérer un **périphérique externe**, ouvrir **Paramètres**.  
> L’écran reste **en écoute NFC/RFID en continu**.

**Sommaire rapide :** [Vue d’ensemble](#vue-densemble) • [Flows](#1-flows) • [Historique](#2-historique) • [Cercle](#3-cercle-central-scan) • [Texte](#4-texte-scannez-un-tag) • [Points](#5-4-points-animés) • [Périphérique](#6-périphérique-externe) • [Émulation](#7-émulation) • [Paramètres](#8-paramètres--mode-hack)

---

## Vue d’ensemble

<table>
  <thead>
    <tr>
      <th></th>
      <th>N°</th>
      <th>Élément</th>
      <th>Emplacement</th>
      <th>Icône</th>
      <th>Action (Tap)</th>
      <th>Appui long</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="9" valign="top" align="center">
        <img src="https://github.com/user-attachments/assets/a99f9811-f0fc-4a94-9991-d42d11b5caf5" alt="Accueil" width="260"><br>
        <sub>— Aperçu de l’écran d’accueil —</sub>
      </td>
      <td>1</td><td><a href="#1-flows"><strong>Flows</strong></a></td><td>Haut gauche</td><td>graphe</td><td>Ouvre <code>flows</code></td><td>Aide contextuelle</td>
    </tr>
    <tr>
      <td>2</td><td><a href="#2-historique"><strong>Historique</strong></a></td><td>Haut droit</td><td>horloge</td><td>Ouvre <code>history</code></td><td>Aide contextuelle</td>
    </tr>
    <tr>
      <td>3</td><td><a href="#3-cercle-central-scan"><strong>Cercle central</strong></a></td><td>Centre</td><td>cercle</td><td>Ouvre <code>tags</code></td><td>Aide dirigée</td>
    </tr>
    <tr>
      <td>4</td><td><a href="#4-texte-scannez-un-tag"><strong>Texte “Scannez un Tag”</strong></a></td><td>Centre</td><td>texte</td><td>—</td><td>—</td>
    </tr>
    <tr>
      <td>5</td><td><a href="#5-4-points-animés"><strong>4 points animés</strong></a></td><td>Centre</td><td>••••</td><td>—</td><td>—</td>
    </tr>
    <tr>
      <td>6</td><td><a href="#6-périphérique-externe"><strong>Périphérique externe</strong></a></td><td>Contextuel</td><td>carte</td><td>Ouvre <code>device/{id}</code></td><td>Aide lecture/écriture/diag.</td>
    </tr>
    <tr>
      <td>7</td><td><a href="#7-émulation"><strong>Émulation</strong></a></td><td>Bas gauche</td><td>puce</td><td>Ouvre <code>emulate</code></td><td>Aide HCE/limitations</td>
    </tr>
    <tr>
      <td>8</td><td><a href="#8-paramètres--mode-hack"><strong>Paramètres / Mode Hack</strong></a></td><td>Bas droit</td><td>engrenage</td><td>Ouvre <code>settings</code></td><td>Toggle Mode Hack</td>
    </tr>
  </tbody>
</table>

---

## 1. Flows
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/c54d2636-ea77-478c-825d-28faebdea256" alt="Flows" width="160">
      <br><sub>— Gestion des workflows —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> gérer les workflows</li>
        <li><b>Tap :</b> ouvre <code>flows</code></li>
        <li><b>Appui long :</b> aide contextuelle</li>
        <li><b>Complétion :</b> lister, créer, éditer, dupliquer, activer</li>
      </ul>
      <p><i>Astuce :</i> crée un flow vide puis active-le pour un test de scan.</p>
    </td>
  </tr>
</table>

---

## 2. Historique
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/7fe00d9f-4217-4966-ad5f-11eea0d676be" alt="Historique" width="120">
      <br><sub>— Logs récents —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> consulter lectures et écritures récentes</li>
        <li><b>Tap :</b> ouvre <code>history</code></li>
        <li><b>Appui long :</b> aide et filtres</li>
        <li><b>Complétion :</b> chronologie filtrable par type, date, tag</li>
      </ul>
      <p><i>Filtres rapides :</i> <code>type:read</code>, <code>type:write</code>, <code>uid:XXXX</code>.</p>
    </td>
  </tr>
</table>

---

## 3. Cercle central (Scan)
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/812f2edc-2238-4cbb-b7ed-b1487819e8b8" alt="Cercle central" width="200">
      <br><sub>— Interaction principale —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> interaction principale</li>
        <li><b>Tap :</b> ouvre <code>tags</code></li>
        <li><b>Appui long :</b> aide dirigée vers le bas</li>
        <li><b>Complétion :</b> animation “respiration”; si tag détecté → popup Scan → <code>tag/{uid}</code></li>
      </ul>
      <p><i>Gestes :</i> viser la zone NFC. Éviter les coques métalliques.</p>
    </td>
  </tr>
</table>

---

## 4. Texte “Scannez un Tag”
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/f7ef9852-338b-4175-9f8b-ba50387be933" alt="Texte Scan" width="200">
      <br><sub>— Feedback état —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Idle :</b> opacité 100 %</li>
        <li><b>Scan :</b> opacité 60 %, vibration à l’ouverture de la popup</li>
      </ul>
    </td>
  </tr>
</table>

---

## 5. 4 points animés
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/6e0e537e-6e49-4f70-9449-ed0af765224f" alt="Points animés" width="200">
      <br><sub>— Progression —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> feedback de progression</li>
        <li><b>Comportement :</b> synchronisés avec le cercle; boucle pendant le scan, arrêt ensuite</li>
      </ul>
    </td>
  </tr>
</table>

---

## 6. Périphérique externe
<table>
  <caption><strong>Périphérique externe</strong></caption>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5377b745-5e6c-4ecd-a36a-a94304411630" alt="Device prêt" width="110"><br>
      <b>Prêt</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e0c97abc-4887-4c92-983f-e7404aa49a1c" alt="Device initialisation" width="110"><br>
      <b>Initialisation</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c8f846d4-c686-4af4-8bc6-af04b2de729a" alt="Device erreur" width="110"><br>
      <b>Erreur</b>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <ul>
        <li>Pastille : verte</li>
        <li>Actions : lecture/écriture/diag disponibles</li>
        <li>Tap : <code>device/{id}</code></li>
        <li>Appui long : aide</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>Pastille : orange</li>
        <li>Actions : bloquées jusqu’à prêt</li>
        <li>Conseil : attendre l’initialisation</li>
        <li>Suivi : barre d’état</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>Pastille : rouge</li>
        <li>Action : <i>Réessayer</i> + lien diagnostic/logs</li>
        <li>Appui long : aide diagnostic</li>
        <li>Indicateur : code erreur</li>
      </ul>
    </td>
  </tr>
</table>

---

## 7. Émulation
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/8ba850e8-9525-4a67-a260-8d61678a06f8" alt="Émulation" width="70">
      <br><sub>— HCE —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> page d’émulation</li>
        <li><b>Tap :</b> ouvre <code>emulate</code></li>
        <li><b>Appui long :</b> aide HCE et limites</li>
        <li><b>Complétion :</b> démarrer/arrêter, état <code>ON/OFF</code>, afficher l’UID émulé si dispo</li>
      </ul>
      <p><i>Note HCE :</i> dépend du matériel et des API Android.</p>
    </td>
  </tr>
</table>

---

## 8. Paramètres / Mode Hack
<table>
  <caption><strong>Paramètres</strong></caption>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/76288ad4-9bef-4567-bc78-40dedc49f950" alt="Paramètres" width="90"><br>
      <b>Paramètres</b>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/c0c63b07-a0e7-4536-84cb-b180f50b8c09" alt="Paramètres Hack" width="90"><br>
      <b>Mode Hack</b>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <p><b>Bouton Paramètres</b></p>
      <ul>
        <li><b>Action :</b> tap <code>settings</code></li>
        <li><b>Effet :</b> ouvre les réglages généraux</li>
        <li><b>Sections :</b> NFC, Émulation, Périphériques, Journal</li>
      </ul>
    </td>
    <td valign="top">
      <p><b>Bouton Paramètres Mode Hack</b></p>
      <ul>
        <li><b>Action :</b> appui long sur l’icône</li>
        <li><b>Effet :</b> bascule Hack Mode, snackbar, couleur, persistance</li>
        <li><b>Indicateur :</b> l’icône Hack remplace l’icône normale</li>
        <li><b>Note :</b> réservé aux usages avancés</li>
      </ul>
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="#accueil-home">⬆️ Retour en haut</a> • <a href="#vue-densemble">Résumé</a> • <a href="#7-émulation">Émulation</a>
</p>
# Page d’attente de Scan

<p align="center">
  <a href="#vue-densemble-scan"><img src="https://img.shields.io/badge/Etat-Scan%20en%20cours-yellow?style=for-the-badge"></a>
  <a href="#6-bouton-annuler"><img src="https://img.shields.io/badge/Actions-Annuler%20•%20Logs%20•%20Aide-blue?style=for-the-badge"></a>
  <a href="#8-succès--échec"><img src="https://img.shields.io/badge/Résultat-Succès%20%7C%20Échec-orange?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif
> Attendre la présentation d’un tag **NFC/RFID**, fournir un **feedback visuel/haptique**, afficher des **logs temps réel**, puis ouvrir la fiche **`tag/{uid}`** en cas de succès.

**Sommaire rapide :** [Vue d’ensemble](#vue-densemble-scan) • [Cercle](#1-cercle-de-scan) • [Texte](#2-texte-scan) • [Points](#3-points-animés) • [Logs](#4-logs-temps-réel) • [Haptique/Son](#5-haptique--son) • [Annuler](#6-bouton-annuler) • [Timeout/Erreurs](#7-timeout--erreurs) • [Succès/Échec](#8-succès--échec)

---

## Vue d’ensemble (Scan)
<table>
  <thead>
    <tr>
      <th></th>
      <th>N°</th>
      <th>Élément</th>
      <th>Rôle</th>
      <th>Comportement</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="8" valign="top" align="center">
        <img src="https://github.com/user-attachments/assets/812f2edc-2238-4cbb-b7ed-b1487819e8b8" alt="Popup Scan" width="220"><br>
        <sub>— Overlay de scan —</sub>
      </td>
      <td>1</td><td><a href="#1-cercle-de-scan"><strong>Cercle de scan</strong></a></td><td>Focalise l’action</td><td>Animation “respiration”</td>
    </tr>
    <tr>
      <td>2</td><td><a href="#2-texte-scan"><strong>Texte “Scannez un Tag”</strong></a></td><td>Instruction</td><td>Opacité 60 % pendant le scan</td>
    </tr>
    <tr>
      <td>3</td><td><a href="#3-points-animés"><strong>4 points animés</strong></a></td><td>Progression</td><td>Synchronisés avec le cercle</td>
    </tr>
    <tr>
      <td>4</td><td><a href="#4-logs-temps-réel"><strong>Logs temps réel</strong></a></td><td>Debug/retour</td><td>UID, techno, erreurs</td>
    </tr>
    <tr>
      <td>5</td><td><a href="#5-haptique--son"><strong>Haptique / Son</strong></a></td><td>Feedback</td><td>Vibration au start/success</td>
    </tr>
    <tr>
      <td>6</td><td><a href="#6-bouton-annuler"><strong>Bouton Annuler</strong></a></td><td>Quitter</td><td>Stoppe l’écoute</td>
    </tr>
    <tr>
      <td>7</td><td><a href="#7-timeout--erreurs"><strong>Timeout / Erreurs</strong></a></td><td>Sécurité</td><td>Message + Réessayer</td>
    </tr>
    <tr>
      <td>8</td><td><a href="#8-succès--échec"><strong>Succès / Échec</strong></a></td><td>Sortie</td><td>Route <code>tag/{uid}</code> ou fermeture</td>
    </tr>
  </tbody>
</table>

---

## 1. Cercle de scan
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/812f2edc-2238-4cbb-b7ed-b1487819e8b8" alt="Cercle" width="180">
      <br><sub>— Cœur de l’overlay —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> zone de focus utilisateur</li>
        <li><b>Animation :</b> pulsation continue</li>
        <li><b>Hitbox :</b> centrée, large</li>
      </ul>
      <p><i>Conseil :</i> tenir le tag parallèle à l’antenne.</p>
    </td>
  </tr>
</table>

---

## 2. Texte “Scannez un Tag”
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/f7ef9852-338b-4175-9f8b-ba50387be933" alt="Texte Scan" width="200">
      <br><sub>— Instruction —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Idle :</b> 100 %</li>
        <li><b>Scan :</b> 60 % + vibration au lancement</li>
      </ul>
    </td>
  </tr>
</table>

---

## 3. Points animés
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/6e0e537e-6e49-4f70-9449-ed0af765224f" alt="Points" width="200">
      <br><sub>— Indice de progression —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Rôle :</b> signaler l’activité de lecture</li>
        <li><b>Sync :</b> calés sur le cycle du cercle</li>
      </ul>
    </td>
  </tr>
</table>

---

## 4. Logs temps réel
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://img.shields.io/badge/Logs-UID%20•%20Techno%20•%20Statut-informational">
      <br><sub>— Zone debug —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Contenu :</b> UID, type, ATQA/SAK, résultat</li>
        <li><b>Niveau :</b> normal ou verbeux (Mode Hack)</li>
      </ul>
      <p><i>Astuce :</i> copier l’UID depuis les logs pour les tests.</p>
    </td>
  </tr>
</table>

---

## 5. Haptique / Son
<ul>
  <li><b>Start :</b> courte vibration</li>
  <li><b>Succès :</b> vibration + bip optionnel</li>
  <li><b>Échec :</b> vibration courte</li>
</ul>

---

## 6. Bouton Annuler
<ul>
  <li><b>Tap :</b> ferme l’overlay et stoppe l’écoute</li>
  <li><b>Raccourci :</b> bouton retour Android accepté</li>
</ul>

---

## 7. Timeout / Erreurs
<ul>
  <li><b>Timeout :</b> message “Aucun tag détecté” + <i>Réessayer</i></li>
  <li><b>Collision / erreur I/O :</b> affiche le code et propose diagnostic</li>
</ul>

---

## 8. Succès / Échec
<ul>
  <li><b>Succès :</b> navigation vers <code>tag/{uid}</code></li>
  <li><b>Échec :</b> rester sur l’overlay et proposer <i>Réessayer</i> / <i>Fermer</i></li>
</ul>

---

<p align="center">
  <a href="#page-dattente-de-scan">⬆️ Retour en haut</a> • <a href="#vue-densemble-scan">Résumé</a> • <a href="#6-bouton-annuler">Annuler</a>
</p>
