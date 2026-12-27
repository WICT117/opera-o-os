# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.4.0`)**  
> Ce dépôt sert uniquement de page vitrine, d'espace de retours et de suivi d'avancement. Aucun code source, binaire ni image système n'est disponible au téléchargement pour le moment — les premières publications publiques arriveront à partir de la **`v1.0`**.

---

## Aperçu

<table>
  <tr>
    <td align="center"><img src="assets/splash.png" alt="Écran de démarrage Opera-O OS" width="240" /><br /><sub><b>Écran de démarrage Opera-O OS</b></sub></td>
    <td align="center"><img src="assets/mode-shaula.png" alt="Interface tactile Mode Shaula" width="240" /><br /><sub><b>Interface tactile — Mode Shaula</b></sub></td>
    <td align="center"><img src="assets/mode-dev.png" alt="HUD télémétrie Mode Dev" width="240" /><br /><sub><b>HUD télémétrie — Mode Dev</b></sub></td>
  </tr>
</table>

---

## Objectifs du projet

- **Linux natif de bout en bout :** remplacer entièrement Android par un système léger, maîtrisé et autonome sur batterie comme sur secteur.
- **Inférence IA locale sur mesure :** développer un moteur dédié ([`shaula-engine`](https://github.com/WICT117/shaula-engine)) pensé pour les contraintes d'un smartphone modeste (ARM NEON, gestion thermique et énergétique).
- **Interface tactile directe :** offrir une interface fluide et réactive rendue directement sur framebuffer, sans pile graphique lourde.

## Matériel de référence & état actuel (`v0.4.0`)

- **Matériel cible :** Samsung Galaxy A12 (`SM-A125F`, SoC MediaTek Helio P35 / `mt6765`, 8× Cortex-A53 `aarch64`, 4 Go de RAM, 128 Go de stockage).
- **Système, horloge & démarrage :** Gentoo Linux natif (`aarch64`, OpenRC) avec écran de démarrage personnalisé **Opera-O OS**, synchronisation horaire automatique sur le réseau local sans internet (`a12-time-sync`) et restauration RTC au démarrage.
- **Noyau Linux custom (`4.19.188`) :** compilé à partir des sources officielles Samsung (`A125FXXS6CXJ5`), avec table OPP corrigée sur le cluster `cpu4–7` (`MT_CPU_DVFS_LL`) en diviseurs natifs :
  - `cpu0–3` à **`2 301 MHz` réels** et `cpu4–7` à **`1 800 MHz` réels** (mesurés sur les registres PLL, parité mono-cœur `cpu4 / cpu0` de **77,4 % – 80,1 %**).
  - Compatibilité **100 %** conservée avec les modules Wi-Fi d'origine (**617/617** symboles compatibles, 0 erreur `cpufreq`/`sspm`/`eem`).
- **Énergie, thermique & réseau :**
  - **Bypass batterie matériel & télémétrie électrique :** alimentation directe sur chargeur (`0 mA` sur la batterie), bandeau `PORT ~W / COUR / CHG|AUT|PLEINE|BYPASS` et calibration matérielle CPU sur 101 points (`0–100 %`).
  - **Suivi thermique CPU (`mtktscpu`) :** indicateur `TEMP XXC` sur le HUD Dev et alerte visuelle flamme dans l'interface Shaula au-dessus de `50 °C` (benchmark 8 cœurs NEON validé à `63,5 °C` max sans throttling).
  - **Réseau local isolé & override Wi-Fi :** Wi-Fi restreint au réseau local sans accès internet sortant, coupure manuelle (`ARRET (MAN)`), désactivation systématique en `LPM` et coupure automatique (`ARRET (OV)`) en `NML` uniquement lorsqu'un lien USB data est branché.
  - **Mode discret logiciel :** baisse du rétroéclairage LCD à 40 % avec restauration exacte et filtre bas contraste sombre avec trame verticale 1 px, compatible veille et actif sur Dev et Shaula.
- **Double interface tactile native sur framebuffer :**
  - **Mode Dev (HUD télémétrie) :** suivi en direct CPU, RAM, stockage, température (`TEMP`), électricité (`PORT`/`COUR`), batterie/bypass, réseau, console système, 3 boutons tactiles (`LANCER SHAULA`, `MODELE`, `ETEINDRE`) et accès direct à la page tactile **`PARAMETRES`**.
  - **Mode Shaula :** interface dédiée avec avatar, alerte thermique par icône flamme à 60 FPS, historique de chat jusqu'à 100 messages avec barre de défilement proportionnelle et scroll tactile fluide 60 Hz à inertie, clavier virtuel AZERTY 4 rangées, indicateurs matériels (batterie/bypass, Wi-Fi, FPS) et bascule instantanée vers le mode Dev.
- **Pont GPU USB CUDA :** détection automatique d'un PC hôte équipé d'un GPU NVIDIA CUDA en USB pour activer des modèles plus lourds (`8B GPU` et `12B GPU`) depuis le bouton `MODELE`, avec repli automatique en local en moins de 4 s au débranchement.
- **Contrôles de charge batterie :** plafond de charge (`ARRET` / `80%` / `70%`) et charge lente (`ARRET` / `ACTIF`), réglables depuis la page `PARAMETRES`.
- **Bac à sable Debian 12 isolé (10 Go) :** espace dédié à Shaula, sans réseau et non-root, avec **Mode Exploration** autonome et vue tactile `BAC A SABLE` (`JOURNAL` / `FICHIERS`).
- **Jeux tactiles avec Shaula :** bouton `JEUX` sur l'écran Chat, page `JEUX AVEC SHAULA`, **Morpion** et **Échecs** jouables contre Shaula.
- **Moteur IA associé :** [`shaula-engine`](https://github.com/WICT117/shaula-engine).

## Nouveautés de la `v0.4.0` (27 décembre 2026)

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

> Consulter l'historique complet et les captures archivées de toutes les versions : [**CHANGELOG.md**](CHANGELOG.md)

## Feuille de route jusqu'à la `v1.0`

- **Optimisation continue :** calibration thermique et performances, amélioration de l'ergonomie tactile et de la gestion énergétique.
- **Stabilisation & ouverture :** durcissement système, documentation complète et ouverture publique pour la **`v1.0`**.

## Retours & discussions

Le projet est encore jeune, mais les retours et les suggestions sont les bienvenus :

- **Proposer une idée ou faire un retour :** ouvre une demande dans l'onglet [**Issues**](https://github.com/WICT117/opera-o-os/issues/new/choose) (*Retour ou suggestion*).
- **Discuter du projet :** rejoins l'onglet [**Discussions**](https://github.com/WICT117/opera-o-os/discussions).
- **Moteur IA associé :** [WICT117/shaula-engine](https://github.com/WICT117/shaula-engine).

---

*© WICT117 — Opera-O OS*
