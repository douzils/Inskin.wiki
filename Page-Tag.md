<html>
<body>
<!--StartFragment--><html><head></head><body><p>Voici une <strong>version 100% Markdown (GFM)</strong> qui rend correctement dans un Wiki GitHub (pas de HTML, liens d’ancrage internes, Mermaid au bon format). Copie-colle tel quel :</p>
<hr>
<h1>Page <strong>Tag</strong> (Détail)</h1>
<blockquote>
<p>Page centrée sur <strong>un tag scanné</strong> : infos techniques + <strong>actions rapides</strong> (copier, émuler, formater, écrire) + navigation vers historique, liste et détail.<br>
L’écran respecte les préférences d’accessibilité (réduction d’animations, contrastes).</p>
</blockquote>
<blockquote>
<p>[!IMPORTANT]<br>
Cette page comporte <strong>17 éléments</strong> interactifs.</p>
</blockquote>
<hr>
<h2>Sommaire</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#vue-densemble">Vue d’ensemble</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#layout--elements">Layout &amp; éléments</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#resume-express">Résumé express</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#details-des-17-elements">Détails des 17 éléments</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#securite-cadenas">Sécurité (cadenas)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#stockage--visualisation">Stockage &amp; visualisation</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#etats--evenements">États &amp; événements</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#accessibilite--feedback">Accessibilité &amp; feedback</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#telemetrie-optionnel">Télémétrie (optionnel)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#criteres-dacceptation-dod">Critères d’acceptation (DoD)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#routes">Routes</a></p>
</li>
</ul>
<hr>
<h2>Vue d’ensemble</h2>
<ul>
<li>
<p><strong>Haut</strong> : Retour, Historique, Type, Infos secteurs, UID</p>
</li>
<li>
<p><strong>Centre</strong> : Cercle + icône (custom) + <strong>Cadenas</strong> (sécurité)</p>
</li>
<li>
<p><strong>Bas</strong> : Nom, Stockage utilisé, <strong>Barre + Légende</strong>, “Plus d’infos” → <strong>Chevron</strong> vers le détail</p>
</li>
</ul>
<hr>
<h2>Layout &amp; éléments</h2>
<h3>Resume express</h3>
### Résumé express

| #  | Élément               | Emplacement       | Icône/Visuel                  | Tap (court)                 | Long-press (aide)            |
|---:|-----------------------|-------------------|-------------------------------|-----------------------------|------------------------------|
| 1  | **Retour**            | Haut gauche       | Chevron ◀                     | Accueil                     | —                            |
| 2  | **Historique**        | Haut droit        | Horloge                       | `history`                   | Panneau d’aide bas           |
| 3  | **Type du tag**       | Haut centre       | Libellé type                  | **Copie** du type           | Aide sur le type             |
| 4  | **Infos secteurs**    | Sous le type      | `#secteurs / #blocs / B/bloc` | **Copie**                   | Aide structure + cas du tag  |
| 5  | **UID**               | Sous infos        | UID formaté                   | **Copie UID**               | Aide “Qu’est-ce qu’un UID ?” |
| 6  | **Copier**            | Rang 1/4 à gauche | Icône “copie”                 | **Attente de scan** (clone) | Aide sur limites             |
| 7  | **Émuler**            | Rang 2/4 à gauche | Puce                          | **ON/OFF** émulation        | Aide HCE & limites           |
| 8  | **Formater**          | Rang 3/4 à droite | Gomme/disque                  | **Attente de scan**         | Aide portée/risques          |
| 9  | **Écrire**            | Rang 4/4 à droite | Stylo                         | Ouvre **page d’écriture**   | Aide gabarits/encodage       |
| 10 | **Cercle + icône**    | Centre            | Antenne NFC (par défaut)      | **Liste des tags**          | **Sélecteur d’icônes**       |
| 11 | **Cadenas**           | Coin HD du cercle | R/W + couleurs                | **Popup sécurité**          | Aide protections             |
| 12 | **Nom du tag**        | Sous le cercle    | Texte                         | **Copie**                   | **Renommer**                 |
| 13 | **Stockage utilisé**  | Sous le nom       | utilisé/total                 | Alterne **bits/blocs/%**    | Aide unités                  |
| 14 | **Barre de stockage** | Sous #13          | Segments colorés              | Détail/simplification       | Vue brute colorisée          |
| 15 | **Légende**           | Sous la barre     | Pastilles                     | Affiche **%**               | Glossaire                    |
| 16 | **Plus d’infos**      | Pied de page      | Lien texte                    | Scroll vers **détail**      | —                            |
| 17 | **Chevron détail**    | Sous #16          | Chevron ▼                     | Scroll vers **détail**      | —                            |

<p><strong>Popup “Sécurité” (tap)</strong><br>
Champs : <em>Mot de passe actuel</em> (si verrouillé), <em>Nouveau mot de passe</em>, <em>Confirmation</em><br>
Options : <strong>Se souvenir</strong>, <strong>Lecture</strong>, <strong>Écriture</strong><br>
Actions : <strong>Annuler</strong>, <strong>Valider</strong></p>
<blockquote>
<p>[!WARNING]<br>
Certaines protections sont <strong>irréversibles</strong> selon la techno. Demander <strong>confirmation explicite</strong>.</p>
</blockquote>
<hr>
<h2>Stockage &amp; visualisation</h2>
<ul>
<li>
<p><strong>Stockage utilisé</strong> : alterne <strong>bits</strong>, <strong>blocs</strong>, <strong>%</strong></p>
</li>
<li>
<p><strong>Barre segmentée</strong> (ex.) : Système ~15 %, Sécurité ~25 %, Données ~30 %, Libre = reste</p>
</li>
<li>
<p><strong>Légende</strong> : pastilles + <strong>%</strong> (optionnels)</p>
</li>
</ul>
<hr>
<h2>Etats &amp; evenements</h2>
<pre><code class="language-mermaid">stateDiagram-v2
    [*] --&gt; Viewing

    Viewing --&gt; CopyWait: Tap "Copier"
    CopyWait --&gt; Viewing: Clone done / cancel / fail

    Viewing --&gt; Emulating: Tap "Émuler" (ON)
    Emulating --&gt; Viewing: Tap "Émuler" (OFF)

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
<h2>Accessibilite &amp; feedback</h2>
<ul>
<li>
<p><strong>Haptique</strong> : copies, ON/OFF émulation, validation sécurité</p>
</li>
<li>
<p><strong>TalkBack</strong> : <code inline="">contentDescription</code> complets (ex. <em>“Sécurité : écriture protégée, mot de passe connu”</em>)</p>
</li>
<li>
<p><strong>Réduction d’animations</strong> : désactiver la rotation de l’anneau si demandé</p>
</li>
<li>
<p><strong>Contrastes</strong> : pastilles/segments ≥ <strong>AA</strong></p>
</li>
</ul>
<hr>
<h2>Telemetrie (optionnel)</h2>
<p><code inline="">tag_open</code>, <code inline="">copy_requested</code>, <code inline="">copy_completed</code>, <code inline="">emulation_on</code>, <code inline="">emulation_off</code>,<br>
<code inline="">format_requested</code>, <code inline="">format_completed</code>, <code inline="">write_open</code>, <code inline="">security_open</code>, <code inline="">security_applied</code>,<br>
<code inline="">name_changed</code>, <code inline="">unit_toggled(bits|blocks|percent)</code>, <code inline="">legend_percent_shown</code>.</p>
<hr>
<h2>Criteres d’acceptation (DoD)</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Retour</strong> → Accueil ; <strong>Historique</strong> → <code inline="">history</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Type / Secteurs / UID / Nom</strong> : tap = <strong>copie</strong>, long-press = <strong>aide</strong> (ou <strong>renommer</strong> pour Nom)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Copier / Émuler / Formater / Écrire</strong> : tap = action, long-press = aide</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Émulation</strong> : anneau vert animé ON/OFF conforme</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Cadenas</strong> : états (vert/gris/orange) + badges <strong>R/W</strong> ; <strong>popup</strong> complète</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Stockage</strong> : unités OK ; barre segmentée + légende avec %</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Plus d’infos / Chevron</strong> : scroll vers la section <strong>Détail</strong></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Accessibilité</strong> : labels TalkBack, contrastes, retours haptiques</p>
</li>
</ul>
<hr>
<h2>Routes</h2>
<pre><code>home
history
tags            (liste)
tag/{uid}       (cette page)
copy_wait
format_wait
write
</code></pre></body></html><!--EndFragment-->
</body>
</html>Voici une **version 100% Markdown (GFM)** qui rend correctement dans un Wiki GitHub (pas de HTML, liens d’ancrage internes, Mermaid au bon format). Copie-colle tel quel :

---

# Page **Tag** (Détail)

> Page centrée sur **un tag scanné** : infos techniques + **actions rapides** (copier, émuler, formater, écrire) + navigation vers historique, liste et détail.
> L’écran respecte les préférences d’accessibilité (réduction d’animations, contrastes).

> \[!IMPORTANT]
> Cette page comporte **17 éléments** interactifs.

---

## Sommaire

* [[Vue d’ensemble](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#vue-densemble)](#vue-densemble)
* [[Layout & éléments](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#layout--elements)](#layout--elements)

  * [[Résumé express](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#resume-express)](#resume-express)
  * [[Détails des 17 éléments](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#details-des-17-elements)](#details-des-17-elements)
* [[Sécurité (cadenas)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#securite-cadenas)](#securite-cadenas)
* [[Stockage & visualisation](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#stockage--visualisation)](#stockage--visualisation)
* [[États & événements](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#etats--evenements)](#etats--evenements)
* [[Accessibilité & feedback](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#accessibilite--feedback)](#accessibilite--feedback)
* [[Télémétrie (optionnel)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#telemetrie-optionnel)](#telemetrie-optionnel)
* [[Critères d’acceptation (DoD)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#criteres-dacceptation-dod)](#criteres-dacceptation-dod)
* [[Routes](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#routes)](#routes)

---

## Vue d’ensemble

* **Haut** : Retour, Historique, Type, Infos secteurs, UID
* **Centre** : Cercle + icône (custom) + **Cadenas** (sécurité)
* **Bas** : Nom, Stockage utilisé, **Barre + Légende**, “Plus d’infos” → **Chevron** vers le détail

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

> \[!NOTE]
> **Émulation ON** : anneau **vert pointillé** qui tourne autour du cercle. Tap à nouveau → **OFF**.

---

### Details des 17 éléments

1. **Retour** — Chevron ◀ → Accueil
2. **Historique** — Tap : `history` · Long-press : info-bulle bas
3. **Type du tag** — Tap : **copie** · Long-press : fiche “type”
4. **Infos secteurs** — Tap : **copie** · Long-press : secteurs/blocs + spécificités du tag scanné
5. **UID** — Tap : **copie** · Long-press : rôle/limites de l’UID
6. **Copier le tag** — Tap : **écran d’attente** (présenter le tag cible) · Long-press : ce qui est copiable (techno/ACL/clefs)
7. **Émuler le tag** — Tap : **ON/OFF** (anneau animé) · Long-press : HCE & compatibilités
8. **Formater le tag** — Tap : **écran d’attente** + confirmation · Long-press : portée (NDEF, blocs, clefs)
9. **Écrire sur le tag** — Tap : **page d’écriture** (NDEF/RAW) · Long-press : gabarits, encodage, preview
10. **Cercle + icône** — Tap : **liste des tags** · Long-press : **sélecteur d’icônes**
11. **Cadenas (sécurité)** — Voir section **Sécurité** (états, badges **R/W**, popup)
12. **Nom du tag** — Par défaut : *Type + numéro* (ex. “NTAG215 #0042”) · Tap : **copie** · Long-press : **renommer**
13. **Stockage utilisé** — Tap : alterne **bits ↔ blocs ↔ %** · Long-press : aide unités
14. **Barre de stockage** — Segments : **Système** (orange), **Sécurité** (rouge), **Données** (bleu), **Libre** (gris) · Tap : plus/moins de détail · Long-press : **vue brute** par blocs/secteurs
15. **Légende** — Tap : affiche les **%** · Long-press : glossaire (NDEF, TLV, ACL, keys…)
16. **Plus d’informations** — Tap : scroll vers la **section de détail**
17. **Chevron vers détail** — Tap : scroll vers la **section de détail**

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

> \[!WARNING]
> Certaines protections sont **irréversibles** selon la techno. Demander **confirmation explicite**.

---

## Stockage & visualisation

* **Stockage utilisé** : alterne **bits**, **blocs**, **%**
* **Barre segmentée** (ex.) : Système \~15 %, Sécurité \~25 %, Données \~30 %, Libre = reste
* **Légende** : pastilles + **%** (optionnels)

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
```

---

## Accessibilite & feedback

* **Haptique** : copies, ON/OFF émulation, validation sécurité
* **TalkBack** : `contentDescription` complets (ex. *“Sécurité : écriture protégée, mot de passe connu”*)
* **Réduction d’animations** : désactiver la rotation de l’anneau si demandé
* **Contrastes** : pastilles/segments ≥ **AA**

---

## Telemetrie (optionnel)

`tag_open`, `copy_requested`, `copy_completed`, `emulation_on`, `emulation_off`,
`format_requested`, `format_completed`, `write_open`, `security_open`, `security_applied`,
`name_changed`, `unit_toggled(bits|blocks|percent)`, `legend_percent_shown`.

---

## Criteres d’acceptation (DoD)

* [ ] **Retour** → Accueil ; **Historique** → `history`
* [ ] **Type / Secteurs / UID / Nom** : tap = **copie**, long-press = **aide** (ou **renommer** pour Nom)
* [ ] **Copier / Émuler / Formater / Écrire** : tap = action, long-press = aide
* [ ] **Émulation** : anneau vert animé ON/OFF conforme
* [ ] **Cadenas** : états (vert/gris/orange) + badges **R/W** ; **popup** complète
* [ ] **Stockage** : unités OK ; barre segmentée + légende avec %
* [ ] **Plus d’infos / Chevron** : scroll vers la section **Détail**
* [ ] **Accessibilité** : labels TalkBack, contrastes, retours haptiques

---

## Routes

```
home
history
tags            (liste)
tag/{uid}       (cette page)
copy_wait
format_wait
write
```