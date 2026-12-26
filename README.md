# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.3.3`)**  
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

## Matériel de référence & état actuel (`v0.3.3`)

- **Matériel cible :** Samsung Galaxy A12 (`SM-A125F`, SoC MediaTek Helio P35 / `mt6765`, 8× Cortex-A53 `aarch64`, 4 Go de RAM, 128 Go de stockage).
- **Système & démarrage :** Gentoo Linux natif (`aarch64`, OpenRC) avec écran de démarrage personnalisé **Opera-O OS**.
- **Noyau Linux custom (`4.19.188`) :** compilé à partir des sources officielles Samsung (`A125FXXS6CXJ5`), avec table OPP corrigée sur le cluster `cpu4–7` (`MT_CPU_DVFS_LL`) en diviseurs natifs :
  - `cpu0–3` à **`2 301 MHz` réels** et `cpu4–7` à **`1 800 MHz` réels** (mesurés sur les registres PLL, parité mono-cœur `cpu4 / cpu0` de **77,4 % – 80,1 %**).
  - Compatibilité **100 %** conservée avec les modules Wi-Fi d'origine (**617/617** symboles compatibles, 0 erreur `cpufreq`/`sspm`/`eem`).
- **Énergie, discrétion & réseau :**
  - **Bypass batterie matériel** activable au tactile : alimentation directe sur chargeur (`0 mA` sur la batterie) pour limiter la chauffe et préserver la cellule en usage prolongé.
  - **Mode discret logiciel (`DISCRET : OFF / ON`)** : baisse du rétroéclairage LCD à 40 % avec restauration exacte, filtre bas contraste sombre avec trame verticale 1 px, compatible avec la mise en veille et actif sur les modes Dev et Shaula.
  - **Réseau local isolé :** Wi-Fi restreint au réseau local uniquement, sans accès internet sortant.
- **Double interface tactile native sur framebuffer :**
  - **Mode Dev (HUD télémétrie) :** suivi en direct CPU, RAM, stockage, températures, batterie/bypass, réseau, console système et 3 boutons tactiles (`LANCER SHAULA`, `MODELE`, `ETEINDRE`).
  - **Mode Shaula :** interface dédiée avec avatar, historique de chat jusqu'à 100 messages avec barre de défilement proportionnelle et scroll tactile fluide 60 Hz à inertie, clavier virtuel AZERTY 4 rangées, indicateurs matériels (batterie/bypass, Wi-Fi, FPS) et bascule instantanée vers le mode Dev.
- **Pont GPU USB CUDA :** détection automatique d'un PC hôte équipé d'un GPU NVIDIA CUDA en USB pour activer des modèles plus lourds (`8B GPU` et `12B GPU`) depuis le bouton `MODELE`, avec repli automatique en local en moins de 4 s au débranchement.
- **Moteur IA associé :** [`shaula-engine`](https://github.com/WICT117/shaula-engine).

## Nouveautés de la `v0.3.3` (26 décembre 2026)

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
