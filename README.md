# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.3.2`)**  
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

## Matériel de référence & état actuel (`v0.3.2`)

- **Matériel cible :** Samsung Galaxy A12 (`SM-A125F`, SoC MediaTek Helio P35 / `mt6765`, 8× Cortex-A53 `aarch64`, 4 Go de RAM, 128 Go de stockage).
- **Système & démarrage :** Gentoo Linux natif (`aarch64`, OpenRC) avec écran de démarrage personnalisé **Opera-O OS**.
- **Noyau Linux custom (`4.19.188`) :** compilé à partir des sources officielles Samsung (`A125FXXS6CXJ5`), avec table OPP corrigée sur le cluster `cpu4–7` (`MT_CPU_DVFS_LL`) en diviseurs natifs :
  - `cpu0–3` à **`2 301 MHz` réels** et `cpu4–7` à **`1 800 MHz` réels** (mesurés sur les registres PLL, parité mono-cœur `cpu4 / cpu0` de **77,4 % – 80,1 %**).
  - Compatibilité **100 %** conservée avec les modules Wi-Fi d'origine (**617/617** symboles compatibles, 0 erreur `cpufreq`/`sspm`/`eem`).
- **Énergie & réseau :**
  - **Bypass batterie matériel** activable au tactile : alimentation directe sur chargeur (`0 mA` sur la batterie, `24,7 °C`) pour limiter la chauffe et préserver la cellule en usage prolongé.
  - **Réseau local isolé :** Wi-Fi restreint au réseau local uniquement, sans accès internet sortant.
- **Double interface tactile native sur framebuffer :**
  - **Mode Dev (HUD télémétrie) :** suivi en direct CPU, RAM, stockage, températures, batterie/bypass, réseau et console système.
  - **Mode Shaula :** interface dédiée avec avatar, chat local, clavier virtuel AZERTY 4 rangées, indicateurs matériels (batterie/bypass, Wi-Fi, FPS) et bascule instantanée vers le mode Dev.
- **Moteur [`shaula-engine`](https://github.com/WICT117/shaula-engine) :** écrit en C avec noyaux **ARM NEON**, sonde matérielle et profils auto-adaptatifs (cœurs, RAM, température et alimentation).

## Nouveautés de la `v0.3.2` (26 décembre 2026)

- **Déblocage réel du cluster `cpu4–7` (×3,13) :** correction du diviseur matériel PLL qui bridait `cpu4–7` à `575 MHz` réels en `v0.3.1` ; le cluster tourne désormais à **`1 800 MHz` réels** sans erreur firmware.
- **Performances `shaula-engine --bench` quasi doublées :**
  - **NEON `Q8_0` :** **`1,33 – 1,44 Go/s` (`2,36 – 2,55 GFLOPS`)** contre `0,74 Go/s` (`1,31 GFLOPS`) en `v0.3.1` (**+80 % à +95 %**), avec exactitude numérique vérifiée face au scalaire.
  - **NEON `F32` :** **`2,12 – 3,39 Go/s` (`1,06 – 1,69 GFLOPS`)**.
  - **Scalaire `Q8_0` :** **`0,57 – 0,59 Go/s`** contre `0,30 Go/s` (**×1,95**).
- **Thermique & stabilité :** `33,3 °C` au repos, `42,5 °C` en pic sur bench, `70,5 °C` en charge lourde soutenue, bypass batterie actif (`0 mA`).

## Feuille de route jusqu'à la `v1.0`

- **Inférence complète dans `shaula-engine` :** chargement de modèles quantifiés (Q4/Q8), tokenizer et génération de texte 100 % locale.
- **Déport GPU PC par USB :** détection automatique d'un GPU disponible sur un PC via une application compagnon lorsque le téléphone est branché, afin de déporter les calculs lourds avec accord de l'utilisateur.
- **Stabilisation, optimisation & ouverture :** calibration thermique et performances, durcissement système, documentation complète et ouverture publique pour la **`v1.0`**.

## Retours & candidatures testeurs

Le projet est encore jeune, mais les retours et les personnes intéressées pour tester les prochaines étapes sont les bienvenus :

- **Proposer une idée ou faire un retour :** ouvre une demande dans l'onglet [**Issues**](https://github.com/WICT117/opera-o-os/issues/new/choose) (*Retour ou suggestion*).
- **Postuler comme testeur :** utilise le formulaire [*Demande d'accès testeur*](https://github.com/WICT117/opera-o-os/issues/new/choose) (les accès aux versions privées sont accordés au cas par cas).
- **Discuter du projet :** rejoins l'onglet [**Discussions**](https://github.com/WICT117/opera-o-os/discussions).
- **Moteur IA associé :** [WICT117/shaula-engine](https://github.com/WICT117/shaula-engine).

---

*© WICT117 — Opera-O OS*
