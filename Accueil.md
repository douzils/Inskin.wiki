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
