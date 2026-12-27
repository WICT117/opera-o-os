# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.3.4`)**  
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

## Matériel de référence & état actuel (`v0.3.4`)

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
- **Moteur IA associé :** [`shaula-engine`](https://github.com/WICT117/shaula-engine).

## Nouveautés de la `v0.3.4` (27 décembre 2026)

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
