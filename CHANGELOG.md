# Historique des versions — Opera-O OS

Toutes les étapes publiques de la vitrine **Opera-O OS** sont conservées ici (texte et captures archivées par version), du plus récent au plus ancien.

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
