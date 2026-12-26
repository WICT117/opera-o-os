# Opera-O OS

**Distribution Linux embarquée basée sur Gentoo Linux (`aarch64`, OpenRC)**, conçue pour transformer un smartphone Android recyclé en machine autonome dédiée à une IA locale (**Shaula**), sans Android ni dépendance au cloud.

> **Statut : En développement privé (`v0.3.1`)**  
> Ce dépôt sert uniquement de page vitrine, d'espace de retours et de suivi d'avancement. Aucun code source, binaire ni image système n'est disponible au téléchargement pour le moment — les premières publications publiques arriveront à partir de la **`v1.0`**.

---

## Aperçu (`v0.3.1`)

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
- **Inférence IA locale sur mesure :** développer un moteur dédié (`shaula-engine`) pensé pour les contraintes d'un smartphone modeste (ARM NEON, gestion thermique et énergétique).
- **Interface tactile directe :** offrir une interface fluide et réactive rendue directement sur framebuffer, sans pile graphique lourde.

## Matériel de référence & état actuel (`v0.3.1`)

- **Matériel cible :** Samsung Galaxy A12 (`SM-A125F`, SoC MediaTek Helio P35 / `mt6765`, 8× Cortex-A53 `aarch64`, 4 Go de RAM, 128 Go de stockage).
- **Système & démarrage :** Gentoo Linux natif (`aarch64`, OpenRC) avec écran de démarrage personnalisé **Opera-O OS**.
- **Noyau Linux custom :** compilé à partir des sources officielles Samsung (`4.19`), avec alignement des 8 cœurs à **2,30 GHz** (`cpu4–7` débridés de 1,80 GHz à 2,30 GHz) tout en conservant une compatibilité complète avec les modules Wi-Fi d'origine.
- **Énergie & réseau :**
  - **Bypass batterie matériel** activable au tactile : alimentation directe sur chargeur (`0 mA` sur la batterie) pour limiter la chauffe et préserver la cellule en usage prolongé.
  - **Réseau local isolé :** Wi-Fi restreint au réseau local uniquement, sans accès internet sortant.
- **Double interface tactile native sur framebuffer :**
  - **Mode Dev (HUD télémétrie) :** suivi en direct CPU, RAM, stockage, températures, batterie/bypass, réseau et console système.
  - **Mode Shaula :** interface dédiée avec avatar, chat local, clavier virtuel AZERTY 4 rangées, indicateurs matériels (batterie/bypass, Wi-Fi, FPS) et bascule instantanée vers le mode Dev.
- **Moteur `shaula-engine` (Brique 1 en place) :** écrit en C avec noyaux **ARM NEON**, sonde matérielle et profils auto-adaptatifs (cœurs, RAM, température et alimentation).

## Feuille de route jusqu'à la `v1.0`

- **Inférence complète dans `shaula-engine` :** chargement de modèles quantifiés (Q4/Q8), tokenizer et génération de texte 100 % locale.
- **Déport GPU PC par USB :** détection automatique d'un GPU disponible sur un PC via une application compagnon lorsque le téléphone est branché, afin de déporter les calculs lourds avec accord de l'utilisateur.
- **Stabilisation, optimisation & ouverture :** calibration thermique et performances, durcissement système, documentation complète et ouverture publique pour la **`v1.0`**.

## Retours & candidatures testeurs

Le projet est encore jeune, mais les retours et les personnes intéressées pour tester les prochaines étapes sont les bienvenus :

- **Proposer une idée ou faire un retour :** ouvre une demande dans l'onglet [**Issues**](https://github.com/WICT117/opera-o-os/issues/new/choose) (*Retour ou suggestion*).
- **Postuler comme testeur :** utilise le formulaire [*Demande d'accès testeur*](https://github.com/WICT117/opera-o-os/issues/new/choose) (les accès aux versions privées sont accordés au cas par cas).
- **Discuter du projet :** rejoins l'onglet [**Discussions**](https://github.com/WICT117/opera-o-os/discussions).

---

*© WICT117 — Opera-O OS*
