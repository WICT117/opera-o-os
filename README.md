# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.4.5`)**  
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

## Matériel de référence & état actuel (`v0.4.5`)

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
- **Jeux tactiles avec Shaula :** bouton `JEUX` sur l'écran Chat, page `JEUX AVEC SHAULA`, **Morpion** et **Échecs** jouables contre Shaula ; aux Échecs, moteur **Stockfish 19 ARM64** et 4 adversaires illustrés (**Hana**, **Rei**, **Aurelia**, **Echidna**).
- **Interface multilingue (6 langues) :** Français, Anglais, Espagnol, Allemand, Italien et Russe via le bouton `LANGUE` de Paramètres, avec claviers tactiles adaptés.
- **Modes Éco & Éco extrême :** sur batterie, le bouton `BYPASS` devient **`ÉCO` | `ÉCO EXTRÊME`** (luminosité, plafonnement CPU, et en Éco extrême cœurs coupés, GPU au minimum et Wi-Fi coupé), avec indicateurs sur les écrans DEV et Chat.
- **Moteur IA associé :** [`shaula-engine`](https://github.com/WICT117/shaula-engine).

## Nouveautés de la `v0.4.5` (28 décembre 2026)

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
