# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.4.7`)**  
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

## Matériel de référence & état actuel (`v0.4.7`)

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
- **Jeux tactiles avec Shaula :** bouton `JEUX` sur l'écran Chat, page `JEUX AVEC SHAULA`, **Morpion** et **Échecs** jouables contre Shaula ; aux Échecs, moteur **Stockfish 19 ARM64** et 4 adversaires illustrés (**Hana**, **Rei**, **Aurelia**, **Echidna**), portrait de l'adversaire en partie, barre d'évaluation blanche et noire, choix du camp (**Blancs** / **Noirs**), interrupteur **Clairvoyance** et easter egg ultra-rare `* But it refused.` en mode **IMPOSSIBLE**.
- **Interface multilingue (6 langues) :** Français, Anglais, Espagnol, Allemand, Italien et Russe via le bouton `LANGUE` de Paramètres, avec claviers tactiles adaptés.
- **Modes Éco & Éco extrême :** sur batterie, le bouton `BYPASS` devient **`ÉCO` | `ÉCO EXTRÊME`** (luminosité, plafonnement CPU, et en Éco extrême cœurs coupés, GPU au minimum et Wi-Fi coupé), avec indicateurs sur les écrans DEV et Chat.
- **GPU matériel PowerVR Rogue GE8320 :** pilote noyau `pvrsrvkm` (`Rogue DDK 1.13`) actif sur `/dev/dri/renderD128` (DVFS `400 / 500 / 680 MHz`), bibliothèques userspace GPU extraites en lecture seule dans `/opt/a12-gpu/` et couche HAL **Vulkan 1.1.131 Compute** initialisée sous Gentoo ARM64 — socle système prêt pour l'accélération hybride CPU + GPU.
- **Moteur IA associé :** [`shaula-engine`](https://github.com/WICT117/shaula-engine).

## Nouveautés de la `v0.4.7` (28 décembre 2026)

- **Jeu d'échecs (Stockfish 19 ARM64 local) :**
  - **Clairvoyance (interrupteur ON/OFF) :** analyse en temps réel du dernier coup du joueur via un second processus Stockfish 19 dédié en arrière-plan (`~0,35–0,45 s` par coup à chaud, sans ralentir l'IA), livre d'ouvertures intégré (**343** positions) et formule de probabilité de gain façon Chess.com, avec **8 badges** dessinés sur la case d'arrivée : **Coup du livre**, **Brillant `!!`**, **Super coup `!`**, **Meilleur coup ★**, **Bon coup ✓**, **Imprécision `?!`**, **Erreur `?`** et **Gaffe `??`**. Le meilleur coup conseillé s'affiche en cas d'imprécision, d'erreur ou de gaffe, et les seuils sont resserrés en fin de partie et sur les mats forcés pour ne plus attribuer de « Meilleur coup » à tort.
  - **Barre d'évaluation blanche et noire :** barre verticale en temps réel à gauche de l'échiquier avec affichage du score (`+2.4`, `-1.8`, `M2`…), orientée selon le camp joué et mutualisant le calcul avec Clairvoyance.
  - **Portrait de l'adversaire en partie :** le libellé de difficulté en haut à droite est remplacé par le portrait encadré de l'adversaire (**Hana**, **Rei**, **Aurelia** ou **Echidna**).
  - **Écran de paramètres rapides & jeu côté Noirs :** nouvel écran après le choix de difficulté permettant de choisir son camp (**Blancs** ou **Noirs**, avec un espace réservé pour de futurs réglages), traduit dans les 6 langues (`fr`, `en`, `es`, `de`, `it`, `ru`) ; support complet côté Noirs (échiquier et tactile retournés, ouverture automatique de Stockfish avec les Blancs, Clairvoyance et annulation adaptées).
  - **Easter egg ultra-rare (`* But it refused.`) :** en mode **IMPOSSIBLE**, probabilité de **1 sur 5 000** sur échec et mat (avec une pièce à proximité) de déclencher une animation plein écran inspirée d'Undertale (cœur pixel rouge qui se fissure et se recolle avec vibrations), suivie d'un coup illégal « règles tordues » (pion qui capture en reculant, fou joué comme une tour, tour jouée comme un fou, cavalier décalé…) laissant un échiquier valide pour poursuivre la partie contre Stockfish 19.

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
