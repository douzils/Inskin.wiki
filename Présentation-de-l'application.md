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
  <a href="#page-dattente-de-scan">⬆️ Retour en haut</a> • <a href="#vue-densemble-scan">Résumé</a> • <a href="#6-bouton-annuler">Annuler</a>
</p>

# Page de Scan en cours

<p align="center">
  <a href="#vue-densemble-scan"><img src="https://img.shields.io/badge/Etat-Scan%20en%20cours-yellow?style=for-the-badge"></a>
  <a href="#6-bouton-annuler"><img src="https://img.shields.io/badge/Actions-Annuler%20•%20Logs%20•%20Aide-blue?style=for-the-badge"></a>
  <a href="#8-succes--echec"><img src="https://img.shields.io/badge/Resultat-Succes%20%7C%20Echec-orange?style=for-the-badge"></a>
</p>

> ### 🎯 Objectif
> Attendre la présentation d’un tag **NFC/RFID**, fournir un **feedback visuel/haptique**, afficher des **logs temps réel**, puis ouvrir **`tag/{uid}`** en cas de succès.

**Sommaire rapide :** [Vue d’ensemble](#vue-densemble-scan) • [Cercle](#1-cercle-de-scan) • [Texte](#2-texte-scannez-un-tag) • [Points](#3-points-animes) • [Logs](#4-logs-temps-reel) • [Haptique/Son](#5-haptique--son) • [Annuler](#6-bouton-annuler) • [Timeout/Erreurs](#7-timeout--erreurs) • [Succès/Échec](#8-succes--echec)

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
        <img src="https://github.com/user-attachments/assets/d3a2105b-d554-4880-8ddf-9d4eb00bc9ae" alt="Vue d'ensemble overlay" width="220"><br>
        <sub>— Aperçu de l’overlay de scan —</sub>
      </td>
      <td>1</td><td><a href="#1-cercle-de-scan"><strong>Cercle de scan</strong></a></td><td>Focalise l’action</td><td>Animation “respiration”</td>
    </tr>
    <tr>
      <td>2</td><td><a href="#2-texte-scannez-un-tag"><strong>Texte “Scannez un Tag”</strong></a></td><td>Instruction</td><td>Opacité 60 % pendant le scan</td>
    </tr>
    <tr>
      <td>4</td><td><a href="#4-logs-temps-reel"><strong>Logs temps réel</strong></a></td><td>Debug/retour</td><td>UID, techno, erreurs</td>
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
      <td>8</td><td><a href="#8-succes--echec"><strong>Succès / Échec</strong></a></td><td>Sortie</td><td>Route <code>tag/{uid}</code> ou fermeture</td>
    </tr>
  </tbody>
</table>

---

## 1. Cercle de scan
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/d875c8f8-ca24-451f-9fe5-e6900fda82cf" alt="Cercle de chargement" width="180">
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

## 2. Texte “Laisser le tags en place”
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/9b8639cc-53d7-4021-937c-33e4361df3e9" alt="Laisser le tags en place" width="220">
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

## 3. Logs temps réel
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/9db8c56a-3834-4900-9f68-798207588518" alt="Logs temps réel" width="220">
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

## 4. Haptique / Son
<ul>
  <li><b>Start :</b> courte vibration</li>
  <li><b>Succès :</b> vibration + bip optionnel</li>
  <li><b>Échec :</b> vibration courte</li>
</ul>

---

## 5. Bouton Annuler
<table>
  <tr>
    <td width="200" valign="top">
      <img src="https://github.com/user-attachments/assets/d5f5d006-8c0e-41ee-8027-505e4672f0c9" alt="Annuler" width="200">
      <br><sub>— Quitter l’overlay —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Tap :</b> ferme l’overlay et stoppe l’écoute</li>
        <li><b>Raccourci :</b> bouton retour Android accepté</li>
      </ul>
    </td>
  </tr>
</table>

---

## 6. Timeout / Erreurs
<ul>
  <li><b>Timeout :</b> message “Aucun tag détecté” + <i>Réessayer</i></li>
  <li><b>Collision / erreur I/O :</b> affiche le code et propose diagnostic</li>
</ul>

---

## 7. Succès / Échec
<ul>
  <li><b>Succès :</b> navigation vers <code>tag/{uid}</code></li>
  <li><b>Échec :</b> rester sur l’overlay et proposer <i>Réessayer</i> / <i>Fermer</i></li>
</ul>

---

<p align="center">
  <a href="#page-dattente-de-scan">⬆️ Retour en haut</a> • <a href="#vue-densemble-scan">Résumé</a> • <a href="#6-bouton-annuler">Annuler</a>
</p>

Page d'attente de scan
![Page D'attente de Scan Vue D'ensemble](https://github.com/user-attachments/assets/464174cb-9b22-45c4-b43d-ef78c8693d89)
<img width="507" height="520" alt="Cercle Central de Chargement 1" src="https://github.com/user-attachments/assets/fad86e17-b218-44d5-8c93-4dac66a91601" />
<img width="531" height="93" alt="Scannez le Tag 2" src="https://github.com/user-attachments/assets/b0af7747-9c16-45dd-a944-dd94879dd6a4" />
<img width="192" height="59" alt="Annuler 3" src="https://github.com/user-attachments/assets/42fee65e-6217-42f1-9776-c82706273dc1" />

Page du Tag
<img width="1080" height="1920" alt="Vue d'ensemble" src="https://github.com/user-attachments/assets/7136ba76-0fb1-4f9f-aa0c-717ddea58d62" />
<img width="112" height="107" alt="Chevron Retour 1" src="https://github.com/user-attachments/assets/63e62d69-ca33-4791-b759-24d755dd899a" />
<img width="106" height="100" alt="Historique 2" src="https://github.com/user-attachments/assets/0d70455a-062b-4eed-a3e4-cd764f2e887e" />
<img width="966" height="118" alt="Type du Tag 3" src="https://github.com/user-attachments/assets/5255f4a7-4106-44ef-bb18-fb9f68aed6da" />
<img width="746" height="77" alt="Information secteur 4" src="https://github.com/user-attachments/assets/282e19a7-9f8e-48f2-bab6-6191a22e80cd" />
<img width="526" height="75" alt="UID 5" src="https://github.com/user-attachments/assets/00179080-82a9-4089-b7f7-d5861905c001" />
<img width="232" height="234" alt="Bouton émulation 6" src="https://github.com/user-attachments/assets/a7fab743-7e52-4e36-9ab7-fe1104f06b24" />
<img width="204" height="196" alt="Bouton Formatage 7" src="https://github.com/user-attachments/assets/347f4d5c-23e7-4040-9071-aeec6a2d784c" />
<img width="209" height="196" alt="Bouton Copier le tag 8" src="https://github.com/user-attachments/assets/e688c838-0ec1-464a-a3d8-de97e3320d54" />
<img width="210" height="206" alt="Bouton Ecrire 9" src="https://github.com/user-attachments/assets/1f795937-49a0-4da8-9761-3a416b4f4966" />
<img width="135" height="135" alt="Cadenas de protection 10" src="https://github.com/user-attachments/assets/75d0001b-60b2-4669-8f5c-9b35df414607" />
<img width="621" height="613" alt="Cercle Central + Logo 11" src="https://github.com/user-attachments/assets/2070fb4f-a37b-4aaa-8c34-c002cf64e014" />
<img width="386" height="119" alt="Nom du Tag 12" src="https://github.com/user-attachments/assets/f41b3191-17da-4a70-bf52-9fc6bb8aba5c" />
<img width="305" height="55" alt="Stockage utilisée 13" src="https://github.com/user-attachments/assets/5546b1e9-8797-48e4-aceb-44f00d3133bd" />
<img width="763" height="69" alt="Barre de Stockage 14" src="https://github.com/user-attachments/assets/ffeaf573-56f2-42cd-8f8e-a9c85bcece8e" />
<img width="528" height="45" alt="Legende Stockage 15" src="https://github.com/user-attachments/assets/8af21b08-d58a-4084-897d-6261fc953173" />
<img width="434" height="66" alt="Plus D'information 16" src="https://github.com/user-attachments/assets/a17c68cc-dbd8-46ab-8c0b-586c1b6bdf31" />
<img width="125" height="70" alt="Chevron Plus 'information" src="https://github.com/user-attachments/assets/9188366b-a9c1-42bc-bd5f-474b483e069f" />

Page de Tag (Détail)

<img width="1080" height="1920" alt="Page de Tag (Détails) Vue d'ensemble" src="https://github.com/user-attachments/assets/d3f4f1e5-e632-4e20-b4d7-e05bc44ed4c2" />
<img width="315" height="129" alt="Resume Badge 1" src="https://github.com/user-attachments/assets/917bd0a0-6a04-4b04-a987-2bfd1759fd17" />
<img width="1268" height="100" alt="Cathégorie 2" src="https://github.com/user-attachments/assets/a254a8d7-2085-4b4b-aae6-0d7a747ded4d" />
<img width="1279" height="376" alt="Information du Badge 3" src="https://github.com/user-attachments/assets/69aa9489-8b1d-4d23-bed4-6e9ae6cde57d" />

Page d'emulation

<img width="1080" height="1920" alt="Page de D'emulation Vue d'ensemble" src="https://github.com/user-attachments/assets/b25e9613-3c16-408f-97ac-aacbf5e3e7c9" />
<img width="112" height="107" alt="Chevron Retour 1" src="https://github.com/user-attachments/assets/63e62d69-ca33-4791-b759-24d755dd899a" />
<img width="106" height="100" alt="Historique 2" src="https://github.com/user-attachments/assets/0d70455a-062b-4eed-a3e4-cd764f2e887e" />
<img width="621" height="613" alt="Cercle Central + Logo 3" src="https://github.com/user-attachments/assets/2070fb4f-a37b-4aaa-8c34-c002cf64e014" />
<img width="386" height="119" alt="Nom du Tag 4" src="https://github.com/user-attachments/assets/f41b3191-17da-4a70-bf52-9fc6bb8aba5c" />
<img width="966" height="118" alt="Type du Tag 5" src="https://github.com/user-attachments/assets/5255f4a7-4106-44ef-bb18-fb9f68aed6da" />
<img width="746" height="77" alt="Information secteur 6" src="https://github.com/user-attachments/assets/282e19a7-9f8e-48f2-bab6-6191a22e80cd" />
<img width="526" height="75" alt="UID 7" src="https://github.com/user-attachments/assets/00179080-82a9-4089-b7f7-d5861905c001" />
<img width="907" height="188" alt="Contenue de l'emulation (tag) 8" src="https://github.com/user-attachments/assets/056e5490-11de-42e8-98dc-0a3cc048f76a" />

Page D'ecriture

<img width="1080" height="1920" alt="Page D'écriture Vue d'ensemble" src="https://github.com/user-attachments/assets/7bbe91fa-a1b1-4626-9656-549dd3d3179e" />
<img width="315" height="129" alt="Resume Badge 1" src="https://github.com/user-attachments/assets/917bd0a0-6a04-4b04-a987-2bfd1759fd17" />
<img width="907" height="188" alt="Contenue du Tag 2" src="https://github.com/user-attachments/assets/056e5490-11de-42e8-98dc-0a3cc048f76a" />
<img width="1294" height="99" alt="Ajouter une Donnée 3" src="https://github.com/user-attachments/assets/c84902ed-f05d-4beb-bc24-2d2282b90c39" />
<img width="306" height="305" alt="Ecrire le badge 4" src="https://github.com/user-attachments/assets/569b8b23-6d73-416e-8f8e-1ba7354ba12f" />

