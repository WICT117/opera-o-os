# Historique des versions — Opera-O OS

Toutes les étapes publiques de la vitrine **Opera-O OS** sont conservées ici (texte et captures archivées par version), du plus récent au plus ancien.

---

## `v0.4.7` — 28 décembre 2026

- **Jeu d'échecs (Stockfish 19 ARM64 local) :**
  - **Clairvoyance (interrupteur ON/OFF) :** analyse en temps réel du dernier coup du joueur via un second processus Stockfish 19 dédié en arrière-plan (`~0,35–0,45 s` par coup à chaud, sans ralentir l'IA), livre d'ouvertures intégré (**343** positions) et formule de probabilité de gain façon Chess.com, avec **8 badges** dessinés sur la case d'arrivée : **Coup du livre**, **Brillant `!!`**, **Super coup `!`**, **Meilleur coup ★**, **Bon coup ✓**, **Imprécision `?!`**, **Erreur `?`** et **Gaffe `??`**. Le meilleur coup conseillé s'affiche en cas d'imprécision, d'erreur ou de gaffe, et les seuils sont resserrés en fin de partie et sur les mats forcés pour ne plus attribuer de « Meilleur coup » à tort.
  - **Barre d'évaluation blanche et noire :** barre verticale en temps réel à gauche de l'échiquier avec affichage du score (`+2.4`, `-1.8`, `M2`…), orientée selon le camp joué et mutualisant le calcul avec Clairvoyance.
  - **Portrait de l'adversaire en partie :** le libellé de difficulté en haut à droite est remplacé par le portrait encadré de l'adversaire (**Hana**, **Rei**, **Aurelia** ou **Echidna**).
  - **Écran de paramètres rapides & jeu côté Noirs :** nouvel écran après le choix de difficulté permettant de choisir son camp (**Blancs** ou **Noirs**, avec un espace réservé pour de futurs réglages), traduit dans les 6 langues (`fr`, `en`, `es`, `de`, `it`, `ru`) ; support complet côté Noirs (échiquier et tactile retournés, ouverture automatique de Stockfish avec les Blancs, Clairvoyance et annulation adaptées).
  - **Easter egg ultra-rare (`* But it refused.`) :** en mode **IMPOSSIBLE**, probabilité de **1 sur 5 000** sur échec et mat (avec une pièce à proximité) de déclencher une animation plein écran inspirée d'Undertale (cœur pixel rouge qui se fissure et se recolle avec vibrations), suivie d'un coup illégal « règles tordues » (pion qui capture en reculant, fou joué comme une tour, tour jouée comme un fou, cavalier décalé…) laissant un échiquier valide pour poursuivre la partie contre Stockfish 19.

<table>
  <tr>
    <td align="center"><img src="assets/v0.4.7/echecs-clairvoyance.png" alt="Échecs — paramètres rapides, Clairvoyance et barre d'évaluation" width="420" /><br /><sub><b>Échecs — paramètres rapides (camp), <code>CLAIRVOYANCE</code>, barre d'évaluation et portrait de l'adversaire</b></sub></td>
  </tr>
</table>

---

## `v0.4.6` — 28 décembre 2026

- **Support GPU matériel PowerVR Rogue GE8320 (Vulkan 1.1.131 Compute)** sur Samsung Galaxy A12 (`SM-A125F` / MediaTek Helio P35 `mt6765`) :
  - Activation et vérification du pilote noyau `pvrsrvkm` (`Rogue DDK 1.13`) sur `/dev/dri/renderD128`, avec gestion DVFS `400 / 500 / 680 MHz`.
  - Extraction propre en lecture seule des **87** bibliothèques userspace GPU correspondantes (**66 Mo**, sans altérer les partitions système) dans `/opt/a12-gpu/`.
  - Initialisation directe de la couche HAL Vulkan 1.1.131 Compute (`vulkan.mt6765.so`, support `shaderFloat16` et `shaderInt8`, 16 Ko de mémoire partagée, 512 invocations par workgroup) sous Gentoo ARM64 via le linker dynamique Android, avec vérification de cohérence numérique exacte face au CPU.
  - Socle système prêt pour l'accélération hybride CPU + GPU.

---

## `v0.4.5` — 28 décembre 2026

- **Interface multilingue (6 langues) :**
  - Français, Anglais, Espagnol, Allemand, Italien et Russe, sélectionnables via le nouveau bouton **`LANGUE`** dans Paramètres, avec changement à chaud sans redémarrage.
  - **+86 glyphes × 9 polices** (cyrillique complet et accents européens) et claviers tactiles adaptés à chaque langue (`AZERTY`, `QWERTY`, `QWERTY+Ñ`, `QWERTZ`, `ЙЦУКЕН`).
  - Adaptation automatique de la langue de Shaula et de ses messages spontanés.
- **Échecs Stockfish 19 ARM64 & 4 adversaires illustrés :**
  - Moteur officiel **Stockfish 19 ARM64** intégré.
  - Nouvel écran **`ÉCHECS : ADVERSAIRE`** avec 4 portraits fanart peints à la main et des personnalités qui laissent deviner la difficulté : **Hana** — *Douceur innocente*, **Rei** — *Lucidité glaciale*, **Aurelia** — *Orgueil royal*, **Echidna** — *Avarice absolue*.
  - Badge de l'adversaire affiché en partie ; noms et traits de caractère traduits dans les 6 langues.
- **Mode Éco & Éco extrême dynamique (sur batterie) :**
  - Sur batterie, le bouton `BYPASS` de Paramètres bascule automatiquement en **`ÉCO` | `ÉCO EXTRÊME`** et redevient `BYPASS` au branchement, avec restauration automatique via le service `a12-eco`.
  - **Éco :** baisse de luminosité de **`-30 %`** par rapport au réglage actuel de l'utilisateur (plancher descendu à **`1 %`**, au curseur comme en Éco) et plafonnement des 8 cœurs aux paliers les plus proches entre clusters (**`1 484` / `1 491 MHz`** via MediaTek PPM).
  - **Éco extrême** (activable uniquement depuis Paramètres) : coupure des 4 gros cœurs **`cpu0–3`**, `cpu4–7` plafonnés à **`948 MHz`**, **mode 1 seul cœur (`cpu4`) pendant la veille écran** (passage en 58 ms, réveil en 20 ms), GPU verrouillé à **`400 MHz`**, coupure automatique du Wi-Fi (`WIFI: ARRET (ECO)`), veille ramenée temporairement à 60 s, HUD DEV ralenti à 1 rafraîchissement toutes les 4 s et pause des messages spontanés de Shaula.
  - **Indicateurs & raccourci :** badge `ECO` / `ECO+` à côté de la batterie sur l'écran DEV, et petite feuille dans l'icône de pile du Chat, cliquable sur batterie pour basculer Normal ↔ Éco (sans jamais activer l'Éco extrême).

<table>
  <tr>
    <td align="center"><img src="assets/v0.4.5/chess-opponents.png" alt="Échecs — sélection de l'adversaire" width="200" /><br /><sub><b>Échecs — <code>ÉCHECS : ADVERSAIRE</code></b></sub></td>
    <td align="center"><img src="assets/v0.4.5/settings-eco.png" alt="Paramètres — Éco et Éco extrême" width="200" /><br /><sub><b>Paramètres — <code>ÉCO</code> | <code>ÉCO EXTRÊME</code></b></sub></td>
    <td align="center"><img src="assets/v0.4.5/chat-eco-leaf.png" alt="Chat Shaula — pile avec feuille Éco" width="200" /><br /><sub><b>Chat Shaula — feuille Éco dans la pile</b></sub></td>
    <td align="center"><img src="assets/v0.4.5/dev-eco-badge.png" alt="Mode Dev — badge ECO" width="200" /><br /><sub><b>Mode Dev — badge <code>ECO</code></b></sub></td>
  </tr>
</table>

---

## `v0.4.0` — 27 décembre 2026

- **Contrôles de charge batterie (Paramètres) :**
  - Deux options tactiles distinctes et persistantes (`a12-charge-ctl` + service OpenRC `a12-charge`).
  - **`PLAFOND CHARGE : ARRET / 80% / 70%`** : limite la charge via `batt_full_capacity` avec une hystérésis de **5 %** ; le bypass batterie manuel reste prioritaire.
  - **`CHARGE LENTE : ARRET / ACTIF`** : réduit le courant de charge d'environ **`1 110 mA`** à environ **`590 mA`** (`siop_level=20`), sans couper le lien USB `rndis0`.
- **Bac à sable Debian 12 isolé (10 Go) & Mode Exploration :**
  - Image disque virtuelle `ext4` *sparse* de **10 Go** (`/var/lib/shaula-sandbox/disk.img`) avec **Debian 12 ARM64** (`bash`, `python3` 3.11), montée en `overlayfs` pour une remise à zéro instantanée (`a12-sandbox reset`).
  - Isolation complète : utilisateur non-root `shaula`, namespaces `unshare` (`pid`/`uts`/`net`/`mnt`, sans réseau), cgroups v2 (**384 Mio** de RAM, **80 %** d'un cœur CPU), `ulimit` et timeout de **12 s** par commande.
  - **Mode Exploration** (`EXPLORATION : ARRET / ACTIF`, service OpenRC `a12-explore`) : Shaula explore son bac à sable de manière autonome toutes les **10 à 15 min**, quand l'écran est actif et que le moteur est libre, et consigne ses essais dans `journal.txt`.
  - **Interface tactile `BAC A SABLE`** accessible depuis Paramètres (`OUVRIR BAC A SABLE`) : onglets `JOURNAL` et `FICHIERS` (lecture d'un fichier au toucher), boutons `ACTUALISER`, `TOUR` (tour d'exploration lancé en arrière-plan) et `RESET` (double appui de confirmation).
- **Jeux tactiles avec Shaula (`JEUX`) :**
  - Nouveau bouton vert **`JEUX`** entre `DEV` et `ETEINDRE` sur l'écran Chat, ouvrant la page **`JEUX AVEC SHAULA`** (6 emplacements : Morpion, Puissance 4, Pierre Feuille Ciseaux, Devine le Nombre, Bataille Navale, Échecs).
  - **Morpion** jouable : niveaux `FACILE` / `NORMAL` / `IMBATTABLE` (minimax vérifié sans aucune défaite), compteur de score `TOI | NUL | SHAULA` avec `RAZ SCORE`, `REJOUER` et petites réactions de Shaula.
  - **Échecs complets** jouables : niveaux `FACILE` / `NORMAL` / `FORT`, joueur avec les Blancs contre Shaula avec les Noirs, règles complètes (roque, prise en passant, promotion, échec et mat, pat) vérifiées par `perft` (profondeurs 1 à 4) et la position Kiwipete, 12 pièces dessinées, réflexion de Shaula en arrière-plan, `ANNULER` / `REJOUER` et réactions de Shaula.
- **Messages spontanés & délai d'attente étendu (120 s) :**
  - Shaula peut envoyer d'elle-même un petit message après un délai aléatoire de **5 à 30 min** d'inactivité (au maximum **2** relances sans réponse).
  - Délai d'attente d'une réponse côté interface porté à **`120 s`**, en cohérence avec le moteur [`shaula-engine`](https://github.com/WICT117/shaula-engine).
- **Easter egg `drm_panic` bleu amélioré :**
  - Déclenché par 15 appuis rapides sur `DISCRET` : faux écran bleu « KERNEL PANIC! » façon `drm_panic`, avec détection dynamique du modèle (`SM-A125F / mt6765`) et Tux en ASCII art.
  - Après **10 s**, lecture complète de *Bad Apple!!* dans le carré du QR code, son routé sur le haut-parleur d'écouteur supérieur (`tinyalsa` + `a12-audio-route`) et vibrations synchronisées sur les basses (**28–55 ms**).
  - Sortie à tout moment par **3 appuis rapides sur Volume -**.

<table>
  <tr>
    <td align="center"><img src="assets/v0.4.0/parametres.png" alt="Paramètres v0.4.0" width="200" /><br /><sub><b>Paramètres — charge & bac à sable</b></sub></td>
    <td align="center"><img src="assets/v0.4.0/bac-a-sable-journal.png" alt="Bac à sable — journal" width="200" /><br /><sub><b>Bac à sable — <code>JOURNAL</code></b></sub></td>
    <td align="center"><img src="assets/v0.4.0/bac-a-sable-fichiers.png" alt="Bac à sable — fichiers" width="200" /><br /><sub><b>Bac à sable — <code>FICHIERS</code></b></sub></td>
    <td align="center"><img src="assets/v0.4.0/mode-shaula.png" alt="Chat Shaula avec bouton JEUX" width="200" /><br /><sub><b>Chat Shaula — bouton <code>JEUX</code></b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/v0.4.0/jeux.png" alt="Page Jeux avec Shaula" width="200" /><br /><sub><b>Page <code>JEUX AVEC SHAULA</code></b></sub></td>
    <td align="center"><img src="assets/v0.4.0/morpion.png" alt="Morpion contre Shaula" width="200" /><br /><sub><b>Morpion contre Shaula</b></sub></td>
    <td align="center"><img src="assets/v0.4.0/echecs-debut.png" alt="Échecs — début de partie" width="200" /><br /><sub><b>Échecs — début de partie</b></sub></td>
    <td align="center"><img src="assets/v0.4.0/echecs-selection.png" alt="Échecs — coups légaux" width="200" /><br /><sub><b>Échecs — coups légaux</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/v0.4.0/echecs-milieu.png" alt="Échecs — milieu de partie" width="200" /><br /><sub><b>Échecs — milieu de partie</b></sub></td>
    <td align="center"><img src="assets/v0.4.0/echecs-mat.png" alt="Échecs — échec et mat" width="200" /><br /><sub><b>Échecs — échec et mat</b></sub></td>
    <td align="center"><img src="assets/v0.4.0/easter-egg-panic.png" alt="Easter egg faux Kernel Panic" width="200" /><br /><sub><b>Easter egg — faux <code>drm_panic</code></b></sub></td>
    <td align="center"><img src="assets/v0.4.0/easter-egg-bad-apple.png" alt="Easter egg Bad Apple dans le QR code" width="200" /><br /><sub><b>Easter egg — <i>Bad Apple!!</i> dans le QR code</b></sub></td>
  </tr>
</table>

---

## `v0.3.4` — 27 décembre 2026

- **Page Paramètres tactile (`a12-settings`) :**
  - Nouveau bouton **`PARAMETRES`** sur le HUD Dev (remplace `DISCRET`), donnant accès à une page de réglages tactiles dédiée avec optimisations de fluidité.
  - Coupure Wi-Fi manuelle intégrée, affichée **`ARRET (MAN)`** sur le HUD.
- **Heure LAN automatique & RTC :**
  - Synchronisation horaire locale sans internet (`a12-time-sync` via le réseau local) et restauration automatique de l'horloge au démarrage (`/etc/local.d/20-a12-rtc-restore.start`).
- **Suivi thermique CPU (`mtktscpu`) :**
  - Indicateur **`TEMP XXC`** en direct sur le HUD Dev (vert `< 42 °C`, jaune `42–49 °C`, rouge `≥ 50 °C`).
  - Icône flamme semi-transparente clignotante par-dessus la constellation Scorpii dans l'UI Shaula au-dessus de **`50 °C`** (hystérésis **`48 °C`**, 60 FPS conservés).
  - Benchmark 8 cœurs NEON validé à **`63,5 °C` max** sans throttling.
- **Override Wi-Fi `ARRET (OV)` affiné :**
  - Le mode `LPM` reste toujours déconnecté du Wi-Fi (sécurité/dépannage).
  - En mode `NML`, le Wi-Fi reste actif sur batterie ou chargeur simple/powerbank et ne passe en **`ARRET (OV)`** que lorsqu'un PC ou un lien USB data (`rndis0`/`usb0`) est branché.
- **Bandeau électricité & calibration CPU `0–100 %` :**
  - Nouvelle ligne **`PORT ~W / COUR / CHG|AUT|PLEINE|BYPASS`** sur le HUD Dev, fonctionnelle en charge comme en bypass batterie.
  - Puissance port estimée par conservation de puissance du convertisseur buck (`U_bat × (I_bat + I_sys) / 0,88`) et table matérielle calibrée sur **101 points** (`/etc/a12-cpu-power-table.json`, mesurée en décharge réelle via `batt_slate_mode = 1` : `0 % → 100 mA / 0,41 W`, `25 % → 157 mA`, `50 % → 345 mA`, `100 % → 552 mA / 2,17 W`).

<table>
  <tr>
    <td align="center"><img src="assets/v0.3.4/mode-dev.png" alt="Mode Dev v0.3.4" width="220" /><br /><sub><b>Mode Dev — <code>v0.3.4</code></b></sub></td>
  </tr>
</table>

---

## `v0.3.3` — 26 décembre 2026

- **Interface Dev (`a12-hud`) :**
  - Nouveau **3e bouton tactile centré `MODELE`** entre `LANCER SHAULA` et `ETEINDRE` pour basculer à chaud entre modèles locaux et modèles GPU distants.
  - Nouvelle option tactile **`DISCRET : OFF / ON`** : mode discret logiciel (rétroéclairage LCD à 40 % avec restauration exacte, filtre C `libshaula_blit.so` bas contraste sombre + trame verticale 1 px, compatible veille `a12-sleep`, actif sur Dev et Shaula).
- **Pont GPU USB CUDA :**
  - Détection automatique d'un PC hôte avec GPU NVIDIA CUDA (`RTX 3050 6 Go`) sur USB.
  - Activation depuis le bouton `MODELE` des profils **`8B GPU`** (`Ministral-8B-Instruct-2410`, **`31,7 tok/s`**) et **`12B GPU`** (`Mistral-Nemo-Instruct-2407`, **`11,6 tok/s`**), avec repli automatique en local en moins de **4 s** au débranchement.
- **Interface tactile Shaula (`a12-shaula`) :**
  - Correction du bug de réinitialisation du chat.
  - Historique porté à **100 messages** avec barre de défilement proportionnelle.
  - **Scroll tactile fluide 60 Hz avec inertie**, accéléré en C (`libshaula_blit.so`, socket UDP persistant, vsync 60 Hz).

<table>
  <tr>
    <td align="center"><img src="assets/v0.3.3/mode-shaula.png" alt="Mode Shaula v0.3.3" width="220" /><br /><sub><b>Mode Shaula — <code>v0.3.3</code></b></sub></td>
    <td align="center"><img src="assets/v0.3.3/mode-dev.png" alt="Mode Dev v0.3.3" width="220" /><br /><sub><b>Mode Dev — <code>v0.3.3</code></b></sub></td>
  </tr>
</table>

---

## `v0.3.2` — 26 décembre 2026

- **Déblocage réel du cluster `cpu4–7` (×3,13) :** correction du diviseur matériel PLL qui bridait `cpu4–7` à `575 MHz` réels en `v0.3.1` ; le cluster tourne désormais à **`1 800 MHz` réels** sans erreur firmware (`cpu0–3` à `2 301 MHz`, parité mono-cœur `cpu4 / cpu0` de `77,4 % – 80,1 %`).
- **Performances `shaula-engine --bench` quasi doublées :**
  - **NEON `Q8_0` :** `1,33 – 1,44 Go/s` (`2,36 – 2,55 GFLOPS`) contre `0,74 Go/s` (`1,31 GFLOPS`) en `v0.3.1` (**+80 % à +95 %**).
  - **NEON `F32` :** `2,12 – 3,39 Go/s` (`1,06 – 1,69 GFLOPS`).
  - **Scalaire `Q8_0` :** `0,57 – 0,59 Go/s` contre `0,30 Go/s` (**×1,95**).
- **Thermique & stabilité :** `33,3 °C` au repos, `42,5 °C` en pic sur bench, `70,5 °C` en charge lourde soutenue, bypass batterie actif (`0 mA`).

---

## `v0.3.1` — 26 décembre 2026

- **Première vitrine publique Opera-O OS :** Gentoo Linux natif (`aarch64`, OpenRC) sur Samsung Galaxy A12 (`SM-A125F`, MediaTek Helio P35 / `mt6765`), écran de démarrage personnalisé **Opera-O OS**, bypass batterie matériel au tactile, Wi-Fi isolé sur réseau local, double interface tactile framebuffer (**Mode Dev** et **Mode Shaula**).

<table>
  <tr>
    <td align="center"><img src="assets/v0.3.1/splash.png" alt="Splash v0.3.1" width="200" /><br /><sub><b>Écran de démarrage — <code>v0.3.1</code></b></sub></td>
    <td align="center"><img src="assets/v0.3.1/mode-shaula.png" alt="Mode Shaula v0.3.1" width="200" /><br /><sub><b>Mode Shaula — <code>v0.3.1</code></b></sub></td>
    <td align="center"><img src="assets/v0.3.1/mode-dev.png" alt="Mode Dev v0.3.1" width="200" /><br /><sub><b>Mode Dev — <code>v0.3.1</code></b></sub></td>
  </tr>
</table>
