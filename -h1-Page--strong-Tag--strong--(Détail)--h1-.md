<blockquote>
<p>Point de contrôle d’un <strong>tag scanné</strong> : copier/émuler/formater/écrire, voir son type, son UID, sa structure et son occupation mémoire.<br>
Tous les éléments clés sont <strong>tap = action</strong> / <strong>long-press = aide</strong>.</p>
</blockquote>
<hr>
<h2>Table des matières</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#objectif">Objectif</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#vue-densemble">Vue d’ensemble</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#layout--%C3%A9l%C3%A9ments">Layout &amp; éléments</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#r%C3%A9sum%C3%A9-express-17-%C3%A9l%C3%A9ments">Résumé express (17 éléments)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#d%C3%A9tails-par-%C3%A9l%C3%A9ment">Détails par élément</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#%C3%A9tat-s%C3%A9curit%C3%A9-cadenas">État sécurité (cadenas)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#stockage--visualisation">Stockage &amp; visualisation</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#%C3%A9tats--flux-principaux">États &amp; flux principaux</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#accessibilit%C3%A9--feedback">Accessibilité &amp; feedback</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#t%C3%A9l%C3%A9m%C3%A9trie-optionnel">Télémétrie (optionnel)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#crit%C3%A8res-dacceptation-dod">Critères d’acceptation (DoD)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#routes">Routes</a></p>
</li>
</ul>
<hr>
<h2>Objectif</h2>
<blockquote>
<p>Page centrée sur <strong>un tag</strong> : informations techniques + <strong>actions rapides</strong> (copie, émulation, formatage, écriture) + <strong>navigation</strong> vers historique, liste et détails étendus.</p>
</blockquote>
<hr>
<h2>Vue d’ensemble</h2>
<ul>
<li>
<p>Haut de page : <strong>retour</strong>, <strong>historique</strong>, <strong>type</strong>, <strong>infos secteurs</strong>, <strong>UID</strong></p>
</li>
<li>
<p>Centre : <strong>cercle + icône</strong> (personnalisable) avec <strong>cadenas</strong> d’état sécurité</p>
</li>
<li>
<p>Bas : <strong>nom</strong>, <strong>stockage utilisé</strong>, <strong>barre de visualisation + légende</strong>, <strong>Plus d’infos</strong> ➜ <strong>chevron</strong> vers le détail</p>
</li>
</ul>
<hr>
<h2>Layout &amp; éléments</h2>
<h3>Résumé express (17 éléments)</h3>

# | Élément | Position | Tap (appui court) | Long-press (aide)
-- | -- | -- | -- | --
1 | Retour | Haut gauche | Accueil | —
2 | Historique | Haut droit | Ouvre history | Tooltip bas : fonctions d’historique
3 | Type du tag | Haut centre | Copie le type | Tooltip bas sur ce type
4 | Infos secteurs | Sous le type | Copie le texte | Tooltip bas : secteurs/blocs/structure
5 | UID | Sous infos secteurs | Copie l’UID | Tooltip bas : “Qu’est-ce qu’un UID ?”
6 | Copier le tag | Rang 1/4 à gauche | Ouvre attente scan (clonage) | Tooltip bas : copie
7 | Émuler le tag | Rang 2/4 à gauche | Active/stoppe l’émulation (contour vert animé) | Tooltip bas : HCE/limites
8 | Formater | Rang 3/4 à droite | Ouvre attente scan (formatage) | Tooltip bas : formatage
9 | Écrire | Rang 4/4 à droite | Ouvre page d’écriture | Tooltip bas : écriture
10 | Cercle + icône | Centre | Ouvre liste des tags | Liste des icônes dispos
11 | Cadenas | Coin HD du cercle | Ouvre popup sécurité | Tooltip bas : sécurisation
12 | Nom du tag | Sous le cercle | Copie le nom | Renommer
13 | Stockage utilisé | Sous le nom | Alterne bits/blocs/% | Tooltip bas : types de données
14 | Barre de stockage | Sous #13 | +/– détail des segments | Tooltip bas : vue brute colorisée
15 | Légende | Sous la barre | Affiche % à côté | Tooltip bas : vocabulaire
16 | “Plus d’informations” | Pied de page | Scroll vers détail | —
17 | Chevron vers détail | Sous #16 | Scroll vers détail | —


<blockquote>
<p>[!NOTE]<br>
Les <strong>4 icônes d’action</strong> (#6–#9) sont regroupées autour du cercle pour un accès rapide.</p>
</blockquote>
<hr>
<h3>Détails par élément</h3>
<ul>
<li>
<p>Icône : chevron ◀</p>
</li>
<li>
<p>Action : retour <strong>Accueil</strong></p>
</li>
</ul>
<ul>
<li>
<p>Icône : horloge</p>
</li>
<li>
<p>Tap → <code inline="">history</code></p>
</li>
<li>
<p>Long-press → panneau d’aide en bas (description des filtres/consultation)</p>
</li>
</ul>
<ul>
<li>
<p>Affiche le <strong>type</strong> détecté (ex. MIFARE Classic 1K, NTAG215, etc.)</p>
</li>
<li>
<p>Tap → copie du type</p>
</li>
<li>
<p>Long-press → aide contextualisée (capacités, normes, usages)</p>
</li>
</ul>
<ul>
<li>
<p>Affiche <strong>#secteurs / #blocs / octets par bloc</strong></p>
</li>
<li>
<p>Tap → copie brute</p>
</li>
<li>
<p>Long-press → aide : structure mémoire + spécificités du tag courant</p>
</li>
</ul>
<ul>
<li>
<p>Affiche l’<strong>UID</strong> (format canonique)</p>
</li>
<li>
<p>Tap → copie UID</p>
</li>
<li>
<p>Long-press → aide : rôle, anti-collision, unicité, limites</p>
</li>
</ul>
<ul>
<li>
<p>Tap → ouvre l’<strong>écran d’attente de scan</strong> pour présenter le tag <strong>cible</strong> (à cloner)</p>
</li>
<li>
<p>Long-press → aide : ce qui est copiable selon techno/clé/ACL</p>
</li>
</ul>
<ul>
<li>
<p>Tap → <strong>toggle émulation</strong> (contour vert pointillé tournant sur le cercle)</p>
</li>
<li>
<p>Re-tap → <strong>stop</strong> émulation (retire le contour)</p>
</li>
<li>
<p>Long-press → aide : HCE, compatibilité et limites matérielles</p>
</li>
</ul>
<ul>
<li>
<p>Tap → <strong>attente de scan</strong> du tag à formater (confirmation avant action)</p>
</li>
<li>
<p>Long-press → aide : ce que le formatage affecte (NDEF, blocs, clés)</p>
</li>
</ul>
<ul>
<li>
<p>Tap → <strong>page d’écriture</strong> (NDEF/RAW selon techno)</p>
</li>
<li>
<p>Long-press → aide : gabarits, encodage, prévisualisation</p>
</li>
</ul>
<ul>
<li>
<p>Icône par défaut = <strong>antenne NFC</strong> (comme Accueil), <strong>personnalisable</strong></p>
</li>
<li>
<p>Tap → <strong>liste des tags</strong> (répertoire)</p>
</li>
<li>
<p>Long-press → <strong>picker d’icônes</strong> (liste filtrable)</p>
</li>
</ul>
<ul>
<li>
<p>Affiche l’<strong>état de protection</strong> (lecture/écriture)</p>
</li>
<li>
<p>Tap → <strong>popup sécurité</strong> (voir section dédiée)</p>
</li>
<li>
<p>Long-press → aide : protections possibles, stockage du mot de passe</p>
</li>
</ul>
<ul>
<li>
<p>Par défaut : <em>Type + numéro fixe</em> (ex. “NTAG215 #0042”)</p>
</li>
<li>
<p>Tap → copie nom</p>
</li>
<li>
<p>Long-press → <strong>renommer</strong> (dialog + validation)</p>
</li>
</ul>
<ul>
<li>
<p>Affiche <strong>utilisé / total</strong></p>
</li>
<li>
<p>Tap → alterne <strong>bits ↔ blocs ↔ %</strong></p>
</li>
<li>
<p>Long-press → aide : unités &amp; conversions</p>
</li>
</ul>
<ul>
<li>
<p>Barre <strong>segmentée</strong> (ex. Système, Sécurité, Données, Libre)</p>
</li>
<li>
<p>Tap → <strong>simplifie/détaille</strong> la vue (granularité)</p>
</li>
<li>
<p>Long-press → <strong>vue brute colorisée</strong> (cases par bloc/secteur)</p>
</li>
</ul>
<ul>
<li>
<p>Couleurs et libellés des segments</p>
</li>
<li>
<p>Tap → affiche les <strong>%</strong> à côté de chaque libellé</p>
</li>
<li>
<p>Long-press → glossaire (NDEF, TLV, ACL, keys…)</p>
</li>
</ul>
<ul>
<li>
<p>Tap → scroll vers la <strong>section Détail</strong> (ancre interne)</p>
</li>
</ul>
<ul>
<li>
<p>Tap → scroll vers la <strong>section Détail</strong> (identique #16)</p>
</li>
</ul>
<hr>
<h2>État sécurité (cadenas)</h2>
<blockquote>
<p>[!IMPORTANT]<br>
<strong>Coin haut-droit du cercle</strong> : indicateur + accès rapide aux réglages de protection.</p>
</blockquote>
<p><strong>Affichages</strong></p>
<ul>
<li>
<p><strong>Sécurisé</strong> : cadenas <strong>fermé</strong>, fond <strong>gris</strong></p>
<ul>
<li>
<p>Badges : <strong>R</strong> (lecture protégée), <strong>W</strong> (écriture protégée)</p>
</li>
<li>
<p><strong>Mot de passe connu</strong> ➜ fond <strong>orange</strong></p>
</li>
</ul>
</li>
<li>
<p><strong>Non sécurisé</strong> : cadenas <strong>ouvert</strong>, fond <strong>vert</strong></p>
</li>
</ul>
<p><strong>Popup “Sécurité” (tap)</strong></p>
<ul>
<li>
<p><strong>Champs</strong> :</p>
<ul>
<li>
<p>Mot de passe <strong>actuel</strong> <em>(si cadenas fermé)</em></p>
</li>
<li>
<p>Nouveau <strong>mot de passe</strong></p>
</li>
<li>
<p><strong>Confirmation</strong> du mot de passe</p>
</li>
</ul>
</li>
<li>
<p><strong>Cases à cocher</strong> : <em>Se souvenir</em>, <em>Lecture</em>, <em>Écriture</em></p>
</li>
<li>
<p><strong>Boutons</strong> : <em>Annuler</em> / <em>Valider</em></p>
</li>
</ul>
<blockquote>
<p>[!WARNING]<br>
Les actions de sécurité sont <strong>irréversibles</strong> sur certains tags. Toujours afficher une <strong>confirmation</strong>.</p>
</blockquote>
<hr>
<h2>Stockage &amp; visualisation</h2>
<ul>
<li>
<p><strong>Stockage utilisé</strong> (#13) alterne l’unité d’affichage (<strong>bits</strong>, <strong>blocs</strong>, <strong>%</strong>).</p>
</li>
<li>
<p><strong>Barre</strong> (#14) : segments typiques (ex.) :</p>
<ul>
<li>
<p><strong>Système</strong> (orange ~15 %)</p>
</li>
<li>
<p><strong>Sécurité</strong> (rouge ~25 %)</p>
</li>
<li>
<p><strong>Données</strong> (bleu ~30 %)</p>
</li>
<li>
<p><strong>Libre</strong> (gris, reste)</p>
</li>
</ul>
</li>
<li>
<p><strong>Légende</strong> (#15) : couleurs + option d’affichage des <strong>pourcentages</strong>.</p>
</li>
</ul>
<hr>
<h2>États &amp; flux principaux</h2>
<pre><code class="language-mermaid">stateDiagram-v2
    [*] --&gt; Viewing

    Viewing --&gt; CopyWait: Tap "Copier"
    CopyWait --&gt; Viewing: Clone done / cancel / fail

    Viewing --&gt; Emulating: Tap "Émuler" (on)
    Emulating --&gt; Viewing: Tap "Émuler" (off)

    Viewing --&gt; FormatWait: Tap "Formater"
    FormatWait --&gt; Viewing: Format done / cancel / fail

    Viewing --&gt; WritePage: Tap "Écrire"
    WritePage --&gt; Viewing: Back

    Viewing --&gt; SecurityPopup: Tap "Cadenas"
    SecurityPopup --&gt; Viewing: Valider / Annuler

    Viewing --&gt; TagsList: Tap "Cercle + icône"
    TagsList --&gt; Viewing: Back
</code></pre>
<hr>
<h2>Accessibilité &amp; feedback</h2>
<ul>
<li>
<p><strong>Haptique</strong> : activation/stop émulation, validations sécurité, copies presse-papiers</p>
</li>
<li>
<p><strong>TalkBack</strong> : <code inline="">contentDescription</code> pour chaque bouton + état (ex. <em>“Sécurité : lecture protégée, mot de passe connu”</em>)</p>
</li>
<li>
<p><strong>Réduction d’animations</strong> : respecter le réglage global ; désactiver la rotation du contour d’émulation si demandé</p>
</li>
<li>
<p><strong>Contrastes</strong> : pastilles &amp; barre ≥ <strong>AA</strong></p>
</li>
</ul>
<hr>
<h2>Télémétrie (optionnel)</h2>
<p>Événements proposés :<br>
<code inline="">tag_open</code>, <code inline="">copy_requested</code>, <code inline="">copy_completed</code>, <code inline="">emulation_on</code>, <code inline="">emulation_off</code>,<br>
<code inline="">format_requested</code>, <code inline="">format_completed</code>, <code inline="">write_open</code>, <code inline="">security_open</code>, <code inline="">security_applied</code>,<br>
<code inline="">name_changed</code>, <code inline="">unit_toggled(bits|blocks|percent)</code>, <code inline="">legend_percent_shown</code>.</p>
<hr>
<h2>Critères d’acceptation (DoD)</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Retour</strong> renvoie Accueil ; <strong>Historique</strong> ouvre <code inline="">history</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Type / Secteurs / UID / Nom</strong> : <strong>tap = copie</strong>, <strong>long-press = aide</strong> (ou renommage pour le Nom)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Copier / Émuler / Formater / Écrire</strong> : tap = action, long-press = aide</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Émulation</strong> : contour vert animé ON/OFF conforme</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Cadenas</strong> : états (vert/gris/orange) et badges <strong>R/W</strong> corrects ; <strong>popup</strong> complète et fonctionnelle</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Stockage</strong> : alternance unités OK ; <strong>barre</strong> segmentée + <strong>légende</strong> avec % au besoin</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Plus d’infos / Chevron</strong> : scroll vers la section Détail</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Accessibilité</strong> : labels TalkBack, contrastes, retours haptiques</p>
</li>
</ul>
<hr>
<h2>Routes</h2>
<pre><code class="language-text">home
history
tags           (liste)
tag/{uid}      (cette page)
copy_wait
format_wait
write
</code></pre>
<hr></body></html><!--EndFragment-->
</body>
</html>Voici un **Markdown prêt à coller** dans ton Wiki GitHub pour la **page Tags** (avec sommaire, tableaux, blocs repliables, callouts GitHub et diagramme Mermaid).

---

# Page **Tag** (Détail)

> Point de contrôle d’un **tag scanné** : copier/émuler/formater/écrire, voir son type, son UID, sa structure et son occupation mémoire.
> Tous les éléments clés sont **tap = action** / **long-press = aide**.

---

## Table des matières

* [[Objectif](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#objectif)](#objectif)
* [[Vue d’ensemble](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#vue-densemble)](#vue-densemble)
* [[Layout & éléments](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#layout--%C3%A9l%C3%A9ments)](#layout--éléments)

  * [[Résumé express (17 éléments)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#r%C3%A9sum%C3%A9-express-17-%C3%A9l%C3%A9ments)](#résumé-express-17-éléments)
  * [[Détails par élément](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#d%C3%A9tails-par-%C3%A9l%C3%A9ment)](#détails-par-élément)
* [[État sécurité (cadenas)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#%C3%A9tat-s%C3%A9curit%C3%A9-cadenas)](#état-sécurité-cadenas)
* [[Stockage & visualisation](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#stockage--visualisation)](#stockage--visualisation)
* [[États & flux principaux](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#%C3%A9tats--flux-principaux)](#états--flux-principaux)
* [[Accessibilité & feedback](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#accessibilit%C3%A9--feedback)](#accessibilité--feedback)
* [[Télémétrie (optionnel)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#t%C3%A9l%C3%A9m%C3%A9trie-optionnel)](#télémétrie-optionnel)
* [[Critères d’acceptation (DoD)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#crit%C3%A8res-dacceptation-dod)](#critères-dacceptation-dod)
* [[Routes](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#routes)](#routes)

---

## Objectif

> Page centrée sur **un tag** : informations techniques + **actions rapides** (copie, émulation, formatage, écriture) + **navigation** vers historique, liste et détails étendus.

---

## Vue d’ensemble

* Haut de page : **retour**, **historique**, **type**, **infos secteurs**, **UID**
* Centre : **cercle + icône** (personnalisable) avec **cadenas** d’état sécurité
* Bas : **nom**, **stockage utilisé**, **barre de visualisation + légende**, **Plus d’infos** ➜ **chevron** vers le détail

---

## Layout & éléments

### Résumé express (17 éléments)

| #  | Élément                   | Position            | Tap (appui court)                                  | Long-press (aide)                      |
| -- | ------------------------- | ------------------- | -------------------------------------------------- | -------------------------------------- |
| 1  | **Retour**                | Haut gauche         | Accueil                                            | —                                      |
| 2  | **Historique**            | Haut droit          | Ouvre `history`                                    | Tooltip bas : fonctions d’historique   |
| 3  | **Type du tag**           | Haut centre         | Copie le **type**                                  | Tooltip bas sur ce **type**            |
| 4  | **Infos secteurs**        | Sous le type        | Copie le texte                                     | Tooltip bas : secteurs/blocs/structure |
| 5  | **UID**                   | Sous infos secteurs | Copie l’**UID**                                    | Tooltip bas : “Qu’est-ce qu’un UID ?”  |
| 6  | **Copier le tag**         | Rang 1/4 à gauche   | Ouvre **attente scan** (clonage)                   | Tooltip bas : copie                    |
| 7  | **Émuler le tag**         | Rang 2/4 à gauche   | **Active/stoppe** l’émulation (contour vert animé) | Tooltip bas : HCE/limites              |
| 8  | **Formater**              | Rang 3/4 à droite   | Ouvre **attente scan** (formatage)                 | Tooltip bas : formatage                |
| 9  | **Écrire**                | Rang 4/4 à droite   | Ouvre **page d’écriture**                          | Tooltip bas : écriture                 |
| 10 | **Cercle + icône**        | Centre              | Ouvre **liste des tags**                           | Liste des **icônes** dispos            |
| 11 | **Cadenas**               | Coin HD du cercle   | Ouvre **popup sécurité**                           | Tooltip bas : sécurisation             |
| 12 | **Nom du tag**            | Sous le cercle      | Copie le **nom**                                   | **Renommer**                           |
| 13 | **Stockage utilisé**      | Sous le nom         | Alterne **bits/blocs/%**                           | Tooltip bas : types de données         |
| 14 | **Barre de stockage**     | Sous #13            | +/– détail des segments                            | Tooltip bas : **vue brute colorisée**  |
| 15 | **Légende**               | Sous la barre       | Affiche **%** à côté                               | Tooltip bas : vocabulaire              |
| 16 | **“Plus d’informations”** | Pied de page        | Scroll vers **détail**                             | —                                      |
| 17 | **Chevron vers détail**   | Sous #16            | Scroll vers **détail**                             | —                                      |

> \[!NOTE]
> Les **4 icônes d’action** (#6–#9) sont regroupées autour du cercle pour un accès rapide.

---

### Détails par élément

<details>
<summary><strong>1) Bouton Retour</strong></summary>

* Icône : chevron ◀
* Action : retour **Accueil**

</details>

<details>
<summary><strong>2) Bouton Historique</strong></summary>

* Icône : horloge
* Tap → `history`
* Long-press → panneau d’aide en bas (description des filtres/consultation)

</details>

<details>
<summary><strong>3) Type du tag</strong></summary>

* Affiche le **type** détecté (ex. MIFARE Classic 1K, NTAG215, etc.)
* Tap → copie du type
* Long-press → aide contextualisée (capacités, normes, usages)

</details>

<details>
<summary><strong>4) Informations secteurs</strong></summary>

* Affiche **#secteurs / #blocs / octets par bloc**
* Tap → copie brute
* Long-press → aide : structure mémoire + spécificités du tag courant

</details>

<details>
<summary><strong>5) UID</strong></summary>

* Affiche l’**UID** (format canonique)
* Tap → copie UID
* Long-press → aide : rôle, anti-collision, unicité, limites

</details>

<details>
<summary><strong>6) Copier le tag</strong></summary>

* Tap → ouvre l’**écran d’attente de scan** pour présenter le tag **cible** (à cloner)
* Long-press → aide : ce qui est copiable selon techno/clé/ACL

</details>

<details>
<summary><strong>7) Émuler le tag</strong></summary>

* Tap → **toggle émulation** (contour vert pointillé tournant sur le cercle)
* Re-tap → **stop** émulation (retire le contour)
* Long-press → aide : HCE, compatibilité et limites matérielles

</details>

<details>
<summary><strong>8) Formater le tag</strong></summary>

* Tap → **attente de scan** du tag à formater (confirmation avant action)
* Long-press → aide : ce que le formatage affecte (NDEF, blocs, clés)

</details>

<details>
<summary><strong>9) Écrire sur le tag</strong></summary>

* Tap → **page d’écriture** (NDEF/RAW selon techno)
* Long-press → aide : gabarits, encodage, prévisualisation

</details>

<details>
<summary><strong>10) Cercle central + icône</strong></summary>

* Icône par défaut = **antenne NFC** (comme Accueil), **personnalisable**
* Tap → **liste des tags** (répertoire)
* Long-press → **picker d’icônes** (liste filtrable)

</details>

<details>
<summary><strong>11) Cadenas (sécurité)</strong></summary>

* Affiche l’**état de protection** (lecture/écriture)
* Tap → **popup sécurité** (voir section dédiée)
* Long-press → aide : protections possibles, stockage du mot de passe

</details>

<details>
<summary><strong>12) Nom du Tag</strong></summary>

* Par défaut : *Type + numéro fixe* (ex. “NTAG215 #0042”)
* Tap → copie nom
* Long-press → **renommer** (dialog + validation)

</details>

<details>
<summary><strong>13) Stockage utilisé</strong></summary>

* Affiche **utilisé / total**
* Tap → alterne **bits ↔ blocs ↔ %**
* Long-press → aide : unités & conversions

</details>

<details>
<summary><strong>14) Barre de visualisation</strong></summary>

* Barre **segmentée** (ex. Système, Sécurité, Données, Libre)
* Tap → **simplifie/détaille** la vue (granularité)
* Long-press → **vue brute colorisée** (cases par bloc/secteur)

</details>

<details>
<summary><strong>15) Légende</strong></summary>

* Couleurs et libellés des segments
* Tap → affiche les **%** à côté de chaque libellé
* Long-press → glossaire (NDEF, TLV, ACL, keys…)

</details>

<details>
<summary><strong>16) “Plus d’informations”</strong></summary>

* Tap → scroll vers la **section Détail** (ancre interne)

</details>

<details>
<summary><strong>17) Chevron vers détail</strong></summary>

* Tap → scroll vers la **section Détail** (identique #16)

</details>

---

## État sécurité (cadenas)

> \[!IMPORTANT]
> **Coin haut-droit du cercle** : indicateur + accès rapide aux réglages de protection.

**Affichages**

* **Sécurisé** : cadenas **fermé**, fond **gris**

  * Badges : **R** (lecture protégée), **W** (écriture protégée)
  * **Mot de passe connu** ➜ fond **orange**
* **Non sécurisé** : cadenas **ouvert**, fond **vert**

**Popup “Sécurité” (tap)**

* **Champs** :

  * Mot de passe **actuel** *(si cadenas fermé)*
  * Nouveau **mot de passe**
  * **Confirmation** du mot de passe
* **Cases à cocher** : *Se souvenir*, *Lecture*, *Écriture*
* **Boutons** : *Annuler* / *Valider*

> \[!WARNING]
> Les actions de sécurité sont **irréversibles** sur certains tags. Toujours afficher une **confirmation**.

---

## Stockage & visualisation

* **Stockage utilisé** (#13) alterne l’unité d’affichage (**bits**, **blocs**, **%**).
* **Barre** (#14) : segments typiques (ex.) :

  * **Système** (orange \~15 %)
  * **Sécurité** (rouge \~25 %)
  * **Données** (bleu \~30 %)
  * **Libre** (gris, reste)
* **Légende** (#15) : couleurs + option d’affichage des **pourcentages**.

---

## États & flux principaux

```mermaid
stateDiagram-v2
    [*] --> Viewing

    Viewing --> CopyWait: Tap "Copier"
    CopyWait --> Viewing: Clone done / cancel / fail

    Viewing --> Emulating: Tap "Émuler" (on)
    Emulating --> Viewing: Tap "Émuler" (off)

    Viewing --> FormatWait: Tap "Formater"
    FormatWait --> Viewing: Format done / cancel / fail

    Viewing --> WritePage: Tap "Écrire"
    WritePage --> Viewing: Back

    Viewing --> SecurityPopup: Tap "Cadenas"
    SecurityPopup --> Viewing: Valider / Annuler

    Viewing --> TagsList: Tap "Cercle + icône"
    TagsList --> Viewing: Back
```

---

## Accessibilité & feedback

* **Haptique** : activation/stop émulation, validations sécurité, copies presse-papiers
* **TalkBack** : `contentDescription` pour chaque bouton + état (ex. *“Sécurité : lecture protégée, mot de passe connu”*)
* **Réduction d’animations** : respecter le réglage global ; désactiver la rotation du contour d’émulation si demandé
* **Contrastes** : pastilles & barre ≥ **AA**

---

## Télémétrie (optionnel)

Événements proposés :
`tag_open`, `copy_requested`, `copy_completed`, `emulation_on`, `emulation_off`,
`format_requested`, `format_completed`, `write_open`, `security_open`, `security_applied`,
`name_changed`, `unit_toggled(bits|blocks|percent)`, `legend_percent_shown`.

---

## Critères d’acceptation (DoD)

* [ ] **Retour** renvoie Accueil ; **Historique** ouvre `history`
* [ ] **Type / Secteurs / UID / Nom** : **tap = copie**, **long-press = aide** (ou renommage pour le Nom)
* [ ] **Copier / Émuler / Formater / Écrire** : tap = action, long-press = aide
* [ ] **Émulation** : contour vert animé ON/OFF conforme
* [ ] **Cadenas** : états (vert/gris/orange) et badges **R/W** corrects ; **popup** complète et fonctionnelle
* [ ] **Stockage** : alternance unités OK ; **barre** segmentée + **légende** avec % au besoin
* [ ] **Plus d’infos / Chevron** : scroll vers la section Détail
* [ ] **Accessibilité** : labels TalkBack, contrastes, retours haptiques

---

## Routes

```text
home
history
tags           (liste)
tag/{uid}      (cette page)
copy_wait
format_wait
write
```

---