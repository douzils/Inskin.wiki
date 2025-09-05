<html>
<body>
<!--StartFragment--><html><head></head><body><p>Voici un <strong>Markdown prêt à coller</strong> dans ton Wiki GitHub (avec titres, alertes, tableaux, détails repliables et diagramme Mermaid).</p>
<hr>
<h1>Accueil (Home)</h1>
<blockquote>
<p>Point d’entrée pour <strong>scanner un tag</strong>, <strong>naviguer</strong> (flows, historique, tags), <strong>émuler</strong>, <strong>gérer les périphériques</strong> et <strong>ouvrir les paramètres</strong>.<br>
L’écran écoute en continu le <strong>NFC/RFID</strong>.</p>
</blockquote>
<blockquote>
<p>[!IMPORTANT]<br>
L’écran comporte <strong>8 éléments</strong> interactifs.</p>
</blockquote>
<hr>
<h2>Table des matières</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-vue-densemble">Vue d’ensemble</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-layout--%C3%A9l%C3%A9ments">Layout &amp; éléments</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#r%C3%A9sum%C3%A9-express">Résumé express</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#d%C3%A9tails">Détails</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-comportement-nfcrfid">Comportement NFC/RFID</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-popup-scan-en-cours">Popup “Scan en cours”</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-%C3%A9tats--%C3%A9v%C3%A9nements">États &amp; événements</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-accessibilit%C3%A9--feedback">Accessibilité &amp; feedback</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-t%C3%A9l%C3%A9m%C3%A9trie--logs-optionnel">Télémétrie &amp; logs (optionnel)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-crit%C3%A8res-dacceptation-dod">Critères d’acceptation (DoD)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-routes">Routes</a></p>
</li>
</ul>
<hr>
<h2>🗺️ Vue d’ensemble</h2>
<p><strong>Éléments présents :</strong> Flows (HL), Historique (HR), <strong>Cercle central (scan)</strong>, Texte “Scannez un Tag”, <strong>4 points</strong> de chargement, <strong>Périphérique externe</strong> (si connecté), <strong>Émulation</strong> (BL), <strong>Paramètres</strong> (BR, long-press = Mode Hack).</p>
<hr>
<h2>🎛️ Layout &amp; éléments</h2>
<h3>Résumé express</h3>

Élément | Emplacement | Icône/Visuel | Appui court | Appui long (aide)
-- | -- | -- | -- | --
Flows | Haut gauche | Nœuds/graph | flows | Tooltip sous le bouton (“Enchaînez des actions…”)
Historique | Haut droit | Horloge | history | Tooltip en bas (“Derniers scans & actions”)
Cercle central (scan) | Centre | Cercle noir + antenne NFC, respiration 1,6 s | tags (liste façon contacts) | Tooltip vers le bas (“Gérez vos tags…”)
Texte | Sous le cercle | “Scannez un Tag” | — | —
4 points | Bas du cercle | Clignotement séquentiel | — | —
Périphérique externe | Carte circulaire (si présent) | Pastille état | device/{id} | Tooltip (“Contrôlez un périphérique…”)
Émulation | Bas gauche | Puce | emulate | Tooltip (“Émulez un tag via HCE…”)
Paramètres | Bas droit | Engrenage | settings | Toggle Mode Hack + changement couleur + snackbar


<h3>Détails</h3>
<ul>
<li>
<p>Icône : nœuds/graph (système nodal)</p>
</li>
<li>
<p>Tap → <code inline="">flows</code></p>
</li>
<li>
<p>Long-press → aide sous le bouton (<em>“Enchaînez des actions à partir d’un scan ou d’un événement système.”</em>), se ferme au relâchement + 1,5 s</p>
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
<p>Long-press → aide en bas (<em>“Consultez vos derniers scans et actions.”</em>)</p>
</li>
</ul>
<ul>
<li>
<p>Visuel : cercle noir + antenne NFC, <strong>pulsation 1,6 s</strong> (easing InOut)</p>
</li>
<li>
<p>Tap → <code inline="">tags</code> (liste style “répertoire de contacts”)</p>
</li>
<li>
<p>Long-press → aide vers le bas (<em>“Gérez vos tags enregistrés, créez des fiches, lancez une action.”</em>)</p>
</li>
</ul>
<ul>
<li>
<p>Idle : 100 %</p>
</li>
<li>
<p>Scan : 60 % + haptique léger à l’ouverture de la popup</p>
</li>
</ul>
<ul>
<li>
<p>Clignotent en séquence (≈ 250 ms/point), en boucle</p>
</li>
<li>
<p>Visibles en <em>Idle</em> et <em>Scan</em>, calés sur l’animation de respiration</p>
</li>
</ul>
<ul>
<li>
<p>Affiché <strong>uniquement</strong> si un périphérique compatible est détecté (ex. Proxmark)</p>
</li>
<li>
<p>Tap → <code inline="">device/{id}</code></p>
</li>
<li>
<p>Long-press → aide (<em>“Lecture/écriture/diagnostic”</em>)</p>
</li>
<li>
<p>Pastille d’état : 🟢/🟠/🔴 (voir tableau)</p>
</li>
</ul>
<ul>
<li>
<p>Icône : puce</p>
</li>
<li>
<p>Tap → <code inline="">emulate</code> (page dérivée de <em>Tag</em>, entièrement modifiable)</p>
</li>
<li>
<p>Long-press → aide (<em>“Émulez un tag compatible via HCE (limitations matérielles possibles).”</em>)</p>
</li>
</ul>
<ul>
<li>
<p>Icône : engrenage</p>
</li>
<li>
<p>Tap → <code inline="">settings</code></p>
</li>
<li>
<p>Long-press → <strong>toggle Mode Hack</strong> + changement de couleur (ex. gris → vert acide) + snackbar <em>“Mode Hack activé/désactivé”</em> (persisté)</p>
</li>
</ul>
<hr>
<h2>📡 Comportement NFC/RFID</h2>
<blockquote>
<p>[!TIP]<br>
<strong>Foreground dispatch</strong> actif sur l’Accueil : tout tag présenté est <strong>détecté</strong> puis <strong>analysé</strong>.</p>
</blockquote>
<ul>
<li>
<p><strong>Mode par défaut (Hack OFF)</strong> : lecture “propre” (UID, techno, NDEF) — <strong>aucune attaque</strong>.</p>
</li>
<li>
<p><strong>Mode Hack ON</strong> : décodage avancé (essais de commandes supportées, heuristiques selon techno, et <strong>périphérique externe</strong> si présent).</p>
</li>
</ul>
<blockquote>
<p>[!WARNING]<br>
Respecter les limites <strong>légales</strong> et <strong>matérielles</strong> du matériel et des technologies ciblées.</p>
</blockquote>
<hr>
<h2>🪄 Popup “Scan en cours”</h2>
<p>S’affiche <strong>plein écran</strong> dès détection du tag.</p>
<ul>
<li>
<p>Cercle central + <strong>3 points animés</strong> (différents des 4 points <em>Idle</em>)</p>
</li>
<li>
<p>Texte : <em>“Ne retirez pas le tag tant que le scan n’est pas terminé…”</em></p>
</li>
<li>
<p><strong>Logs</strong> détaillés en temps réel (zone scroll) : techno, NDEF, essais Hack, erreurs</p>
</li>
<li>
<p><strong>Annulation</strong> : <em>swipe-down</em> ou bouton <em>Annuler</em> → retour Accueil + log “Scan annulé”</p>
</li>
</ul>
<p><strong>Fin de scan</strong></p>
<ul>
<li>
<p>✅ <strong>Succès</strong> → navigation auto vers <code inline="">tag/{uid}</code> (payload : UID, techno, NDEF, métadonnées, diagnostics)</p>
</li>
<li>
<p>⚠️ <strong>Échec</strong> → popup maintenue avec message + <strong>Réessayer</strong> / <strong>Fermer</strong></p>
</li>
</ul>
<hr>
<h2>🔀 États &amp; événements</h2>
<pre><code class="language-mermaid">stateDiagram-v2
    [*] --&gt; Idle

    Idle --&gt; Scanning: Tag détecté
    Scanning --&gt; TagPage: Succès\nnavigate tag/{uid}
    Scanning --&gt; Idle: Annulation / Échec

    Idle --&gt; Route: Tap (Flows/History/Tags/Emulate/Settings/Device)
    Route --&gt; Idle: Back

    Settings: Long-press
    Settings --&gt; Idle: Toggle HackMode (persisté)
</code></pre>
<hr>
<h2>♿ Accessibilité &amp; feedback</h2>
<ul>
<li>
<p><strong>Haptique</strong> : début scan, fin scan, toggle Hack</p>
</li>
<li>
<p><strong>TalkBack</strong> : <code inline="">contentDescription</code> complet (ex. <em>“Périphérique externe : prêt / erreur”</em>)</p>
</li>
<li>
<p><strong>Contraste</strong> : pastille état ≥ <strong>AA</strong></p>
</li>
<li>
<p><strong>Réduire les animations</strong> : <code inline="">Paramètres → Accessibilité</code></p>
</li>
</ul>
<hr>
<h2>📈 Télémétrie &amp; logs (optionnel)</h2>
<p>Événements suggérés :<br>
<code inline="">home_open</code>, <code inline="">nfc_detected</code>, <code inline="">scan_started</code>, <code inline="">scan_succeeded</code>, <code inline="">scan_failed</code>,<br>
<code inline="">hackmode_toggled</code>, <code inline="">nav_click(route)</code>, <code inline="">device_status_changed(state)</code>.</p>
<blockquote>
<p>[!NOTE]<br>
Possibilité d’<strong>export texte</strong> des logs de la popup pour le <strong>debug</strong>.</p>
</blockquote>
<hr>
<h2>✅ Critères d’acceptation (DoD)</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Tous les <strong>taps</strong> ouvrent la <strong>bonne route</strong></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Tous les <strong>long-press</strong> montrent l’<strong>aide</strong> au bon endroit et se referment correctement</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Mode Hack</strong> : long-press sur <strong>Paramètres</strong>, <strong>couleur</strong> à jour, <strong>persistance</strong> OK</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Scan</strong> : popup plein écran, logs live, navigation <code inline="">tag/{uid}</code> au succès, annulation/erreur gérées</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Périphérique externe</strong> : carte visible <strong>seulement si présent</strong>, pastille 🟢/🟠/🔴 correcte, navigation détail OK</p>
</li>
</ul>
<hr>
<h2>🔗 Routes</h2>
<pre><code class="language-text">flows
history
tags
emulate
settings
device/{id}
tag/{uid}
</code></pre></body></html><!--EndFragment-->
</body>
</html>Voici un **Markdown prêt à coller** dans ton Wiki GitHub (avec titres, alertes, tableaux, détails repliables et diagramme Mermaid).

---

# Accueil (Home)

> Point d’entrée pour **scanner un tag**, **naviguer** (flows, historique, tags), **émuler**, **gérer les périphériques** et **ouvrir les paramètres**.
> L’écran écoute en continu le **NFC/RFID**.

> \[!IMPORTANT]
> L’écran comporte **8 éléments** interactifs.

---

## Table des matières

* [[Vue d’ensemble](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-vue-densemble)](#-vue-densemble)
* [[Layout & éléments](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-layout--%C3%A9l%C3%A9ments)](#-layout--éléments)

  * [[Résumé express](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#r%C3%A9sum%C3%A9-express)](#résumé-express)
  * [[Détails](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#d%C3%A9tails)](#détails)
* [[Comportement NFC/RFID](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-comportement-nfcrfid)](#-comportement-nfcrfid)
* [[Popup “Scan en cours”](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-popup-scan-en-cours)](#-popup-scan-en-cours)
* [[États & événements](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-%C3%A9tats--%C3%A9v%C3%A9nements)](#-états--événements)
* [[Accessibilité & feedback](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-accessibilit%C3%A9--feedback)](#-accessibilité--feedback)
* [[Télémétrie & logs (optionnel)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-t%C3%A9l%C3%A9m%C3%A9trie--logs-optionnel)](#-télémétrie--logs-optionnel)
* [[Critères d’acceptation (DoD)](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-crit%C3%A8res-dacceptation-dod)](#-critères-dacceptation-dod)
* [[Routes](https://chatgpt.com/g/g-p-68ac54e3a3e081919fbe5da3505e35a8-inskin/c/68bac196-5294-8331-9ffd-841e72ab3424#-routes)](#-routes)

---

## 🗺️ Vue d’ensemble

**Éléments présents :** Flows (HL), Historique (HR), **Cercle central (scan)**, Texte “Scannez un Tag”, **4 points** de chargement, **Périphérique externe** (si connecté), **Émulation** (BL), **Paramètres** (BR, long-press = Mode Hack).

---

## 🎛️ Layout & éléments

### Résumé express

| Élément                   | Emplacement                   | Icône/Visuel                                     | Appui court                   | Appui long (aide)                                    |
| ------------------------- | ----------------------------- | ------------------------------------------------ | ----------------------------- | ---------------------------------------------------- |
| **Flows**                 | Haut gauche                   | Nœuds/graph                                      | `flows`                       | Tooltip sous le bouton (*“Enchaînez des actions…”*)  |
| **Historique**            | Haut droit                    | Horloge                                          | `history`                     | Tooltip en bas (*“Derniers scans & actions”*)        |
| **Cercle central (scan)** | Centre                        | Cercle noir + antenne NFC, **respiration 1,6 s** | `tags` (liste façon contacts) | Tooltip vers le bas (*“Gérez vos tags…”*)            |
| **Texte**                 | Sous le cercle                | “Scannez un Tag”                                 | —                             | —                                                    |
| **4 points**              | Bas du cercle                 | Clignotement séquentiel                          | —                             | —                                                    |
| **Périphérique externe**  | Carte circulaire (si présent) | Pastille **état**                                | `device/{id}`                 | Tooltip (*“Contrôlez un périphérique…”*)             |
| **Émulation**             | Bas gauche                    | Puce                                             | `emulate`                     | Tooltip (*“Émulez un tag via HCE…”*)                 |
| **Paramètres**            | Bas droit                     | Engrenage                                        | `settings`                    | **Toggle Mode Hack** + changement couleur + snackbar |

> \[!NOTE]
> **Texte “Scannez un Tag”** : opacité **100 %** en *Idle*, **60 %** pendant le scan (+ retour haptique à l’ouverture de la popup).

#### État périphérique externe

| Couleur       | Signification  |
| ------------- | -------------- |
| 🟢 **Vert**   | Prêt           |
| 🟠 **Orange** | Initialisation |
| 🔴 **Rouge**  | Erreur         |

### Détails

<details>
<summary><strong>1) Flows</strong></summary>

* Icône : nœuds/graph (système nodal)
* Tap → `flows`
* Long-press → aide sous le bouton (*“Enchaînez des actions à partir d’un scan ou d’un événement système.”*), se ferme au relâchement + 1,5 s

</details>

<details>
<summary><strong>2) Historique</strong></summary>

* Icône : horloge
* Tap → `history`
* Long-press → aide en bas (*“Consultez vos derniers scans et actions.”*)

</details>

<details>
<summary><strong>3) Cercle central (scan)</strong></summary>

* Visuel : cercle noir + antenne NFC, **pulsation 1,6 s** (easing InOut)
* Tap → `tags` (liste style “répertoire de contacts”)
* Long-press → aide vers le bas (*“Gérez vos tags enregistrés, créez des fiches, lancez une action.”*)

</details>

<details>
<summary><strong>4) Texte “Scannez un Tag”</strong></summary>

* Idle : 100 %
* Scan : 60 % + haptique léger à l’ouverture de la popup

</details>

<details>
<summary><strong>5) 4 points de chargement</strong></summary>

* Clignotent en séquence (≈ 250 ms/point), en boucle
* Visibles en *Idle* et *Scan*, calés sur l’animation de respiration

</details>

<details>
<summary><strong>6) Périphérique externe</strong></summary>

* Affiché **uniquement** si un périphérique compatible est détecté (ex. Proxmark)
* Tap → `device/{id}`
* Long-press → aide (*“Lecture/écriture/diagnostic”*)
* Pastille d’état : 🟢/🟠/🔴 (voir tableau)

</details>

<details>
<summary><strong>7) Émulation</strong></summary>

* Icône : puce
* Tap → `emulate` (page dérivée de *Tag*, entièrement modifiable)
* Long-press → aide (*“Émulez un tag compatible via HCE (limitations matérielles possibles).”*)

</details>

<details>
<summary><strong>8) Paramètres</strong></summary>

* Icône : engrenage
* Tap → `settings`
* Long-press → **toggle Mode Hack** + changement de couleur (ex. gris → vert acide) + snackbar *“Mode Hack activé/désactivé”* (persisté)

</details>

---

## 📡 Comportement NFC/RFID

> \[!TIP]
> **Foreground dispatch** actif sur l’Accueil : tout tag présenté est **détecté** puis **analysé**.

* **Mode par défaut (Hack OFF)** : lecture “propre” (UID, techno, NDEF) — **aucune attaque**.
* **Mode Hack ON** : décodage avancé (essais de commandes supportées, heuristiques selon techno, et **périphérique externe** si présent).

> \[!WARNING]
> Respecter les limites **légales** et **matérielles** du matériel et des technologies ciblées.

---

## 🪄 Popup “Scan en cours”

S’affiche **plein écran** dès détection du tag.

* Cercle central + **3 points animés** (différents des 4 points *Idle*)
* Texte : *“Ne retirez pas le tag tant que le scan n’est pas terminé…”*
* **Logs** détaillés en temps réel (zone scroll) : techno, NDEF, essais Hack, erreurs
* **Annulation** : *swipe-down* ou bouton *Annuler* → retour Accueil + log “Scan annulé”

**Fin de scan**

* ✅ **Succès** → navigation auto vers `tag/{uid}` (payload : UID, techno, NDEF, métadonnées, diagnostics)
* ⚠️ **Échec** → popup maintenue avec message + **Réessayer** / **Fermer**

---

## 🔀 États & événements

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Scanning: Tag détecté
    Scanning --> TagPage: Succès\nnavigate tag/{uid}
    Scanning --> Idle: Annulation / Échec

    Idle --> Route: Tap (Flows/History/Tags/Emulate/Settings/Device)
    Route --> Idle: Back

    Settings: Long-press
    Settings --> Idle: Toggle HackMode (persisté)
```

---

## ♿ Accessibilité & feedback

* **Haptique** : début scan, fin scan, toggle Hack
* **TalkBack** : `contentDescription` complet (ex. *“Périphérique externe : prêt / erreur”*)
* **Contraste** : pastille état ≥ **AA**
* **Réduire les animations** : `Paramètres → Accessibilité`

---

## 📈 Télémétrie & logs (optionnel)

Événements suggérés :
`home_open`, `nfc_detected`, `scan_started`, `scan_succeeded`, `scan_failed`,
`hackmode_toggled`, `nav_click(route)`, `device_status_changed(state)`.

> \[!NOTE]
> Possibilité d’**export texte** des logs de la popup pour le **debug**.

---

## ✅ Critères d’acceptation (DoD)

* [ ] Tous les **taps** ouvrent la **bonne route**
* [ ] Tous les **long-press** montrent l’**aide** au bon endroit et se referment correctement
* [ ] **Mode Hack** : long-press sur **Paramètres**, **couleur** à jour, **persistance** OK
* [ ] **Scan** : popup plein écran, logs live, navigation `tag/{uid}` au succès, annulation/erreur gérées
* [ ] **Périphérique externe** : carte visible **seulement si présent**, pastille 🟢/🟠/🔴 correcte, navigation détail OK

---

## 🔗 Routes

```text
flows
history
tags
emulate
settings
device/{id}
tag/{uid}
```