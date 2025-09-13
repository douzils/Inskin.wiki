<!--
=========================================================
=                     WIKI — UI/UX NFC/RFID             =
=  IMPORTANT: n'utiliser des # titres QUE pour les PAGES =
=  afin que le sommaire GitHub n’affiche QUE les pages.  =
=  Utilisez <div> / <b> / <table> pour les sous-parties. =
=========================================================
-->

<!-- =========================================================
=                        SOMMAIRE GLOBAL                     =
=      Astuce : ces badges ne créent pas d'entrées TOC       =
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
  <img src="https://img.shields.io/badge/Etat-Listening%20NFC%2FRFID-16a34a?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Scan%20%E2%80%A2%20Emulate%20%E2%80%A2%20Logs-2563eb?style=for-the-badge">
  <img src="https://img.shields.io/badge/Mode-Normal%20%7C%20Hack-f97316?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Point d’entrée : scanner un tag, accéder à Flows, Historique, Tags, Émulation, gérer un périphérique externe, ouvrir Paramètres. Écoute <b>NFC/RFID</b> en continu.

<div><b>Vue d’ensemble</b></div>

<table>
  <thead>
    <tr>
      <th></th><th>#</th><th>Élément</th><th>Emplacement</th><th>Icône</th><th>Tap</th><th>Long-press</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="8" valign="top" align="center">
        <img src="https://github.com/user-attachments/assets/a99f9811-f0fc-4a94-9991-d42d11b5caf5" width="260"><br>
        <sub>— Aperçu de l’écran d’accueil —</sub>
      </td>
      <td>1</td><td><a href="#page-flows"><b>Flows</b></a></td><td>Haut gauche</td><td>graphe</td><td><code>flows</code></td><td>Aide</td>
    </tr>
    <tr><td>2</td><td><a href="#page-historique"><b>Historique</b></a></td><td>Haut droit</td><td>horloge</td><td><code>history</code></td><td>Aide</td></tr>
    <tr><td>3</td><td><b>Cercle central</b></td><td>Centre</td><td>cercle</td><td><code>tags</code></td><td>Aide dirigée</td></tr>
    <tr><td>4</td><td><b>Texte “Scannez un Tag”</b></td><td>Centre</td><td>texte</td><td>—</td><td>—</td></tr>
    <tr><td>5</td><td><b>4 points animés</b></td><td>Centre</td><td>••••</td><td>—</td><td>—</td></tr>
    <tr><td>6</td><td><b>Périphérique externe</b></td><td>Contextuel</td><td>carte</td><td><code>device/{id}</code></td><td>Aide L/E/diag</td></tr>
    <tr><td>7</td><td><a href="#page-demulation"><b>Émulation</b></a></td><td>Bas gauche</td><td>puce</td><td><code>emulate</code></td><td>Aide HCE</td></tr>
    <tr><td>8</td><td><a href="#page-parametres"><b>Paramètres / Mode Hack</b></a></td><td>Bas droit</td><td>engrenage</td><td><code>settings</code></td><td>Toggle Hack</td></tr>
  </tbody>
</table>

<div><b>Périphérique externe — États</b></div>
<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/5377b745-5e6c-4ecd-a36a-a94304411630" width="110"><br><b>Prêt</b></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/e0c97abc-4887-4c92-983f-e7404aa49a1c" width="110"><br><b>Init</b></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/c8f846d4-c686-4af4-8bc6-af04b2de729a" width="110"><br><b>Erreur</b></td>
  </tr>
  <tr>
    <td valign="top"><ul><li>Pastille : verte</li><li>Actions L/E/diag OK</li></ul></td>
    <td valign="top"><ul><li>Pastille : orange</li><li>Actions bloquées</li></ul></td>
    <td valign="top"><ul><li>Pastille : rouge</li><li>Réessayer + logs</li></ul></td>
  </tr>
</table>

> 💡 <b>Astuce.</b> Crée un flow vide puis active-le pour tester rapidement un scan.  
> 🧠 <b>Fun fact.</b> NFC fonctionne à ~13,56 MHz ; portée typique &lt; 4 cm — parfait pour du <i>proximité = sécurité</i>.

---

<a id="page-dattente-de-scan"></a>
# Page d’attente de scan

<p align="center">
  <img src="https://img.shields.io/badge/Etat-En%20attente%20de%20tag-64748b?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Pré-scan : cercle neutre, instruction claire, bouton <b>Annuler</b>.

<div><b>Vue d’ensemble</b></div>
<table>
  <thead><tr><th></th><th>#</th><th>Élément</th><th>Rôle</th><th>Comportement</th></tr></thead>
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

> 💬 <b>Tip.</b> Évite les coques magnétiques : elles absorbent le champ NFC.

---

<a id="page-de-scan-en-cours"></a>
# Page de Scan en cours

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Scan%20en%20cours-f59e0b?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Scanner un tag, feedback visuel/haptique, logs temps réel, ouvrir <code>tag/{uid}</code> en succès.

<div><b>Vue d’ensemble</b></div>
<table>
  <thead><tr><th></th><th>#</th><th>Élément</th><th>Rôle</th><th>Comportement</th></tr></thead>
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
    <tr><td>5</td><td><b>Haptique / Son</b></td><td>Feedback</td><td>Vibration / bip</td></tr>
    <tr><td>6</td><td><b>Timeout / Erreurs</b></td><td>Sécurité</td><td>Message + Retry</td></tr>
    <tr><td>7</td><td><b>Succès / Échec</b></td><td>Sortie</td><td><code>tag/{uid}</code> ou fermer</td></tr>
  </tbody>
</table>

> 🛠️ <b>Debug pro.</b> Mode Hack = logs verbeux (ATQA/SAK, Rx/Tx) pour affiner la compatibilité.

---

<a id="page-du-tag"></a>
# Page du Tag

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Tag%20charg%C3%A9-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Copier%20%E2%80%A2%20%C3%89muler%20%E2%80%A2%20Formater%20%E2%80%A2%20%C3%89crire-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Accessibilit%C3%A9-Animations%20r%C3%A9duites%20%E2%80%A2%20Contrastes-6b7280?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Fiche du tag scanné : infos techniques + actions rapides.

<div><b>Vue d’ensemble</b></div>

<table>
  <thead>
    <tr><th></th><th>#</th><th>Élément</th><th>Zone</th><th>Rôle</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="17" align="center" valign="top">
        <img src="https://github.com/user-attachments/assets/7136ba76-0fb1-4f9f-aa0c-717ddea58d62" width="260"><br>
        <sub>— Fiche Tag —</sub>
      </td>
      <td>1</td><td>Retour</td><td>Haut g.</td><td>Navigation</td>
    </tr>
    <tr><td>2</td><td>Historique</td><td>Haut d.</td><td>Trace</td></tr>
    <tr><td>3</td><td>Type du tag</td><td>Haut</td><td>Info</td></tr>
    <tr><td>4</td><td>Infos secteurs</td><td>Sous type</td><td>Info</td></tr>
    <tr><td>5</td><td>UID</td><td>Sous infos</td><td>Identité</td></tr>
    <tr><td>6</td><td>Copier</td><td>Rang 1/4 (g)</td><td>Action</td></tr>
    <tr><td>7</td><td>Émuler</td><td>Rang 2/4 (g)</td><td>Action</td></tr>
    <tr><td>8</td><td>Formater</td><td>Rang 3/4 (d)</td><td>Action</td></tr>
    <tr><td>9</td><td>Écrire</td><td>Rang 4/4 (d)</td><td>Action</td></tr>
    <tr><td>10</td><td>Cercle + icône</td><td>Centre</td><td>Visuel</td></tr>
    <tr><td>11</td><td>Cadenas</td><td>Coin HD</td><td>Sécurité</td></tr>
    <tr><td>12</td><td>Nom du tag</td><td>Sous cercle</td><td>Info</td></tr>
    <tr><td>13</td><td>Stockage utilisé</td><td>Sous nom</td><td>Capacité</td></tr>
    <tr><td>14</td><td>Barre de stockage</td><td>Sous #13</td><td>Capacité</td></tr>
    <tr><td>15</td><td>Légende</td><td>Sous barre</td><td>Capacité</td></tr>
    <tr><td>16</td><td>Plus d’infos</td><td>Pied</td><td>Détails</td></tr>
    <tr><td>17</td><td>Chevron détail</td><td>Sous #16</td><td>Détails</td></tr>
  </tbody>
</table>

<div><b>🔐 Sécurité (cadenas)</b></div>

| État | Icône & fond | Badges |
|---|---|---|
| Non sécurisé | Cadenas <b>ouvert</b>, fond <b>vert</b> | — |
| Sécurisé | Cadenas <b>fermé</b>, fond <b>gris</b> | <b>R</b> lecture · <b>W</b> écriture |
| Mot de passe connu | Fond <b>orange</b> | Selon protections |

Popup : champs <b>MDP actuel / nouveau / confirmation</b>, options <b>Se souvenir / Lecture / Écriture</b>, actions <b>Annuler / Valider</b>.  
⚠️ Certaines protections sont <b>irréversibles</b> selon la techno.

<div><b>💾 Stockage & visualisation</b></div>
<ul>
  <li>Alternance <b>bits ↔ blocs ↔ %</b> (tap).</li>
  <li>Barre segmentée : Système · Sécurité · Données · Libre.</li>
</ul>

> 💡 <b>Astuce UX.</b> Emulation <b>ON</b> → anneau <b>vert pointillé</b> autour du cercle. Tap à nouveau → <b>OFF</b>.  
> 🧬 <b>Fun fact.</b> Des implants NFC (ex. NTAG216) offrent ~888 octets — assez pour une carte de visite 👋.

---

<a id="page-de-tag-detail"></a>
# Page de Tag (Détails)

<p align="center">
  <img src="https://img.shields.io/badge/Etat-D%C3%A9tails%20du%20tag-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Interactions-Copie%20%E2%80%A2%20Aide%20%E2%80%A2%20Plein%20%C3%A9cran-0ea5e9?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Vue détaillée en catégories repliables. Interactions : <b>tap</b>=copie · <b>long-press (nom)</b>=aide globale · <b>long-press (valeur)</b>=aide contextuelle · <b>plein écran</b> (hex/cartes).

<div><b>Vue d’ensemble</b></div>
<table>
  <tr>
    <td width="280" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/d3f4f1e5-e632-4e20-b4d7-e05bc44ed4c2" width="240"><br>
      <sub>— Détails du Tag —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Haut</b> : Icône • Nom (tap=copy, long=rename) • Stockage (tap=unités)</li>
        <li><b>Centre</b> : Sections repliables (Mémoire, NDEF, Sécurité, etc.)</li>
        <li><b>Bas</b> : Données brutes (plein écran), Périphérique, Journal</li>
      </ul>
    </td>
  </tr>
</table>

<div><b>En-tête</b></div>
<pre>
Icône  |  <b>Nom du tag</b> (tap=copy, long-press=rename)
       |  Stockage: <b>USED/TOTAL</b> (tap = bits/blocs/%, long-press = aide unités)
</pre>

<div><b>Catégories (repliables)</b></div>
<ul>
  <li><b>Identification & métadonnées</b> : Famille/Type/Rév., UID, Fab/Batch/Date.</li>
  <li><b>Protocole & radio</b> : ATQA/SAK/ISO, anti-collision, frame size.</li>
  <li><b>Mémoire & structure</b> : Secteurs/Blocs, carte mémoire (plein écran).</li>
  <li><b>NDEF</b> : TLV, CC, records (URI, Text, MIME…), preview/export.</li>
  <li><b>Sécurité & ACL</b> : Clés/Password/ACL, états R/W, popup sécurité.</li>
  <li><b>Authenticité & intégrité</b> : Signatures, compteurs, randoms.</li>
  <li><b>Compteurs & diag</b> : lectures/écritures récentes, erreurs.</li>
  <li><b>Spécifique famille</b> : Value blocks (Classic), SUN (NTAG)…</li>
  <li><b>Données brutes</b> : Hex dump (plein écran, colorisation).</li>
  <li><b>Périphérique externe</b> : état, firmware, journaux.</li>
  <li><b>Journal de lecture</b> : timeline, filtres, export.</li>
</ul>

> 🧪 <b>Exemple MIFARE Classic.</b>  
> Type → copie <b>MIFARE Classic 1K</b> · Long-press Type → fiche (secteurs/blocs, clés A/B, access bits…) · Long-press valeur → <i>16 secteurs, 64 blocs, S0..S3 par défaut, S15 RO</i>.

---

<a id="page-demulation"></a>
# Page d’émulation

<p align="center">
  <img src="https://img.shields.io/badge/Etat-%C3%89mulation%20pr%C3%AAte-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Action-ON%20%2F%20OFF-0ea5e9?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Émuler un tag (HCE) à partir d’un contenu défini.

<div><b>Vue d’ensemble</b></div>
<table>
  <tr>
    <td width="280" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/b25e9613-3c16-408f-97ac-aacbf5e3e7c9" width="240"><br>
      <sub>— Écran d’émulation —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Haut</b> : Retour • Historique</li>
        <li><b>Centre</b> : Cercle + Logo (anneau vert pointillé = <b>ON</b>)</li>
        <li><b>Bas</b> : Nom, Type, Secteurs, UID, Contenu d’émulation</li>
      </ul>
      <br>
      <div><i>Éléments — repères</i></div>
      <table>
        <thead><tr><th>#</th><th>Élément</th><th>Rôle</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Chevron Retour</td><td>Navigation</td></tr>
          <tr><td>2</td><td>Historique</td><td>Logs</td></tr>
          <tr><td>3</td><td>Cercle + Logo</td><td>Visuel (ON/OFF)</td></tr>
          <tr><td>4</td><td>Nom du Tag</td><td>Identification</td></tr>
          <tr><td>5</td><td>Type du Tag</td><td>Caractéristiques</td></tr>
          <tr><td>6</td><td>Information secteur</td><td>Zones/secteurs</td></tr>
          <tr><td>7</td><td>UID</td><td>Identité</td></tr>
          <tr><td>8</td><td>Contenu d’émulation</td><td>Données émulées</td></tr>
        </tbody>
      </table>
    </td>
  </tr>
</table>

> 🔧 <b>Compat. Android.</b> HCE dépend de l’OS et du matériel (antenne, firmware).  
> 🛰️ <b>Fun fact.</b> L’émulation ne peut pas “changer” l’UID matériel des cartes en lecture-seule.

---

<a id="page-decriture"></a>
# Page d’écriture

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Pr%C3%AAte%20%C3%A0%20%C3%A9crire-f97316?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Ajouter%20%E2%80%A2%20%C3%89crire-ef4444?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Composer le contenu puis <b>écrire</b> sur le tag.

<div><b>Vue d’ensemble</b></div>
<table>
  <tr>
    <td width="280" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/7bbe91fa-a1b1-4626-9656-549dd3d3179e" width="240"><br>
      <sub>— Écrire sur le tag —</sub>
    </td>
    <td valign="top">
      <ul>
        <li><b>Haut</b> : Résumé (type, capacité, sécurité)</li>
        <li><b>Centre</b> : Constructeur de contenu (NDEF/RAW)</li>
        <li><b>Bas</b> : Ajouter une donnée • Bouton <b>Écrire le badge</b></li>
      </ul>
      <br>
      <div><i>Éléments — repères</i></div>
      <table>
        <thead><tr><th>#</th><th>Élément</th><th>Rôle</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Résumé</td><td>Contexte/aperçu</td></tr>
          <tr><td>2</td><td>Contenu du tag</td><td>Données à écrire (NDEF/RAW)</td></tr>
          <tr><td>3</td><td>Ajouter une donnée</td><td>Gabarits : URI, Texte, MIME…</td></tr>
          <tr><td>4</td><td>Écrire le badge</td><td>Exécution + feedback + logs</td></tr>
        </tbody>
      </table>
    </td>
  </tr>
</table>

> ✅ <b>Bon réflexe.</b> Avant d’écrire : sauvegarde un dump (hex) → rollback facile.  
> 🧩 <b>Lien utile.</b> Spéc. NDEF (NFC Forum) : https://nfc-forum.org/our-work/specifications-and-application-documents/

---

<a id="page-historique"></a>
# Page D’historique

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Logs%20charg%C3%A9s-22c55e?style=for-the-badge">
  <img src="https://img.shields.io/badge/Filtres-Type%20%E2%80%A2%20Date%20%E2%80%A2%20UID-334155?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Consulter lectures/écritures récentes, filtrer, rechercher, exporter.

<div><b>Vue d’ensemble</b></div>
<ul>
  <li>Chips : <code>type:read</code> · <code>type:write</code> · <code>uid:XXXX</code> · <code>device:external</code></li>
  <li>Recherche (UID, type, texte)</li>
  <li>Cartes log : heure, action, résultat, UID (tap=copy), techno, durée, erreurs</li>
  <li>Actions : export CSV/JSON, effacer filtres, partager entrée</li>
</ul>

<div><b>Détail d’une entrée</b></div>
<ul>
  <li>En-tête : action, statut, timestamp</li>
  <li>Corps : radio params, NDEF (diff), hexdiff (si écriture), source (téléphone/proxmark), lien <code>tag/{uid}</code></li>
</ul>

> 📎 <b>Lien utile.</b> Proxmark3 docs : https://github.com/RfidResearchGroup/proxmark3/wiki

---

<a id="page-flows"></a>
# Page De Flows

<p align="center">
  <img src="https://img.shields.io/badge/Etat-Workspace%20Flows-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Actions-Cr%C3%A9er%20%E2%80%A2%20Dupliquer%20%E2%80%A2%20Activer-0ea5e9?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Gérer les workflows : liste, états, activation rapide.

<div><b>Vue d’ensemble</b></div>

| Nom | État | Déclencheur | Dernier run | Actions |
|---|---|---|---|---|
| Flow A | Actif | Scan tag | 12:42 | ▶ Activer · ✎ Éditer · ⧉ Dupliquer |
| Flow B | Inactif | Bouton | — | ▶ Activer · ✎ Éditer · ⧉ Dupliquer |

> 💡 <b>Tip.</b> Long-press = aperçu YAML / aide.  
> 🤖 <b>Fun fact.</b> Un flow bien pensé réduit 80 % des taps lors d’une campagne d’écritures NDEF.

---

<a id="page-creation-flows"></a>
# Page de Création de Flows

<p align="center">
  <img src="https://img.shields.io/badge/Mode-Assistant%20%2F%20Avanc%C3%A9-14b8a6?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Créer/éditer un flow via assistant (pas-à-pas) ou éditeur (avancé).

<div><b>Vue d’ensemble</b></div>
<ol>
  <li><b>Déclencheur</b> : scan, bouton, timer, webhooks</li>
  <li><b>Conditions</b> : type, UID, contenu, appareil</li>
  <li><b>Actions</b> : copier, écrire, émuler, exporter, HTTP, script</li>
  <li><b>Résumé</b> : validation, nommage, <b>Activer</b></li>
</ol>

<div><b>Éditeur avancé</b></div>
<ul>
  <li>Blocs If/Else, mapping, variables (UID, ATQA/SAK, payload)</li>
  <li>Test à blanc, console, versioning & rollback</li>
</ul>

> 🧰 <b>Astuce.</b> Versionne tes flows : un tag = un pipeline reproductible.

---

<a id="page-repertoire"></a>
# Page de Répertoire

<p align="center">
  <img src="https://img.shields.io/badge/Contenu-Tags%20%E2%80%A2%20Profils%20%E2%80%A2%20Mod%C3%A8les-16a34a?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Référentiel : tags enregistrés, modèles NDEF, profils d’émulation.

<div><b>Vue d’ensemble</b></div>
<ul>
  <li><b>Tags enregistrés</b> : grille/liste, recherche nom/UID/type, tri date/usage</li>
  <li><b>Modèles NDEF</b> : URI, Texte, VCard, Wi-Fi, App… (tap = préremplir écriture)</li>
  <li><b>Profils d’émulation</b> : UID+payloads sauvegardés (ON/OFF rapide)</li>
</ul>

> 🧷 <b>Lien utile.</b> NDEF Records (URI/Text…) — guide Android : https://developer.android.com/guide/topics/connectivity/nfc/nfc#ndef

---

<a id="page-proxmark"></a>
# Page Proxmark

<p align="center">
  <img src="https://img.shields.io/badge/Appareil-Proxmark%20connect%C3%A9-ef4444?style=for-the-badge">
  <img src="https://img.shields.io/badge/Mode-Lire%20%E2%80%A2%20%C3%89crire%20%E2%80%A2%20Sniffer-ef4444?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Piloter un Proxmark : connexion, commandes, scripts, logs.

<div><b>Vue d’ensemble</b></div>
<ul>
  <li><b>Connexion</b> : port, baud, firmware, test</li>
  <li><b>Console</b> : exécuter commandes, historique, presets</li>
  <li><b>Scripts</b> : lancer/arrêter, paramètres, sortie</li>
  <li><b>Logs</b> : temps réel, niveaux (info/debug), export</li>
  <li><b>Sécurité</b> : avertissements (risques d’écriture), confirmations</li>
</ul>

> 🧯 <b>Attention.</b> Certaines commandes écrivent <i>irréversiblement</i>. Toujours <b>dumpez</b> avant test.

---

<a id="page-parametres"></a>
# Page de Paramètres

<p align="center">
  <img src="https://img.shields.io/badge/Cat%C3%A9gories-G%C3%A9n%C3%A9ral%20%E2%80%A2%20NFC%20%E2%80%A2%20%C3%89mulation%20%E2%80%A2%20P%C3%A9riph%C3%A9riques%20%E2%80%A2%20Journal-64748b?style=for-the-badge">
</p>

> <b>🎯 Objectif.</b> Régler l’app : NFC, émulation, périphériques, journal, accessibilité.

<div><b>Vue d’ensemble</b></div>
<ul>
  <li><b>Général</b> : langue, thème, numérisation auto, mode <b>Hack</b> (toggle + snackbar)</li>
  <li><b>NFC</b> : écoute continue, vibrations/sons, collisions, timeouts</li>
  <li><b>Émulation (HCE)</b> : compatibilité, UID dynamique/fixe, profil par défaut</li>
  <li><b>Périphériques</b> : gestion, firmware, autorisations</li>
  <li><b>Journal & télémétrie</b> : niveau logs, anonymisation, export auto</li>
  <li><b>Accessibilité</b> : réduire animations, contrastes, TalkBack labels</li>
</ul>

> 🔗 <b>Ressources utiles.</b>  
> • Android HCE : https://developer.android.com/guide/topics/connectivity/nfc/hce  
> • NFC Forum (spécifications) : https://nfc-forum.org/our-work/specifications-and-application-documents/  
> • MFRC522 (Arduino) : https://github.com/miguelbalboa/rfid

---

<p align="center">
  <sub>💚 Merci ! — Wiki “lecture rapide”, accessible, et prêt à printer en PDF.</sub><br>
  <sub>✍️ Contribuez : PR bienvenues (captures, traductions, exemples) • © Projet NFC/RFID</sub>
</p>
