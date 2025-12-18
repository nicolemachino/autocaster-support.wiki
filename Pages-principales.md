# Pages principales

## `/` — Application principale

- Connexion utilisateur.
- Navigation via plusieurs onglets :
    - **Dashboard** : Vue principale de pilotage.
    - **Show** : Gestion des émissions ou live shows.
    - **TriCaster** : Contrôle/monitoring du matériel TriCaster.
    - **Users** : Gestion des utilisateurs.
    - **Logs** : Accès aux logs.
    - **Services** : Etats et controls des serveurs et runtime.

## Dashboard
- **Mode Autocam** : badge ON/OFF/PAUSE/FREEZE/SPECIAL ; boutons START/STOP et PAUSE/RESUME.
- **Current / Next shot** : libellé `CAMx : MICx(+MICy) - PRESET [state/raison] (score)`.
- **Candidates** : badges `CAMx[:MICx…]` + score ; surlignage du candidat courant/sélectionné.
- **Timers** : Focus / Unfocus / Jitter restants (ms).
- **Presence Tokens** : chips par mic (present/speaking, listening, absent, muted), highlight si mic du shot.
- **Cameras** : badges CAMx, couleur PGM/PRV, bordure “target”, état “moving” pour PTZ.
- **Statuts** : API / TriCaster / Autocam / DIGAS (codes couleur, clic pour message d’erreur).
- **DIGAS** : lignes tag (customText/tag) + item NOW/PAST/NEXT ; bloc debug vignette (buffer, fichier, filtre, erreur).
- **Flux SSE** : alerte si coupure du stream status.

## Show / AutoCam
- **Shows** : liste, Load / Activate / Duplicate / Delete / New.
- **Réglages globaux** : Focus Freeze (ms), Event Timeout (ms), Preset range (P1–P10 … P91–P100), tri des presets (alpha).
- **Mic (MIC1..N)** :
  - Camera (`CAMx`/NONE), PlanType (`PTZ`, `FIXE`, `SEMI-FIXE`), Preset/Macro (désactivé si FIXE), Move/Take macro (optionnel), Poids.
  - Presence timeout (ms), Listen timeout (ms), Jitter/Focus/Unfocus (ms), Threshold dB, Fallback shot.
- **Groupes auto** : générés par caméra, éditables (caméra, preset, planType, poids, timers).
- **Beauty** : caméra, preset, planType, poids, jitter/focus/unfocus.
- **Specials 1–4** : caméra, preset, planType, scénario IN/OUT (`EVT_*` ou `NONE`) ; alerte si IN=OUT.
- **Shots library** : liste d’actions macro par shot (id), réordonnable, réutilisable.
- **Validations** : conflits planType par caméra, macros manquantes (preset → NONE), dépassement mic/cam TriCaster (status error), règle FIXE hors specials → preset NONE.
- **Actions** : Refresh macros (TriCaster), sauvegarde show (recharge si actif).

## Tricaster & API
- **TriCaster** : Host, HTTP port, WS audio/tally ports, camCount (2–16), micCount (1–16), exclude system macros (bool).
- **Seuils micros globaux** (`micThresholds`) : sliders dB par mic + wildcard `*`.
- **Plan timings globaux** : PTZ (ms), FIXE (ms, souvent 0).
- **Macros ON AIR** : macro `CAMx-PGM` par caméra (affiche “missing” si absente).
- **Dashboard → buffer** : enable, buffer index, maxFps (≤1), path image, sendToTricaster (bool).
- **Datalink statut Autocam** : enabled, key (def `autocaster_state`).
- **DIGAS** : chemin XML, polling ms, mapping tags → action (Autocam command, event `EVT_EXT_*`, macro, datalink, thumbnail), filtres.
- **Triggers API externes** : table (label, method GET/POST, path `/trigger/...`, description, type `event|action`).
- **VU micros** : bargraph L/R + mute par mic (SSE mic-levels).
- **Actions** : Save config, Refresh macros, Validate DIGAS XML.

## Users
- **Liste** : username, rôle.
- **Create user** : username, rôle (`admin|operator`), password.
- **Reset password** : nouveau password.
- **Delete** : suppression utilisateur.

## Logs
- **Infos** : fichier courant (nom, taille), `maxFiles` (rétention).
- **Actions** : Download (fichier courant), Clear (vider), régler Max files (met à jour `system.json` et rotation).

## Service (Admin Ops)
- **Trigger server** : start / stop / restart, état (running, host, port, lastError).
- **Web service** : état (dot), version API, host, port, baseURL.
- **Stop app** : bouton danger pour arrêter tout le process (UI+API), nécessite restart manuel.
- **À propos** : versions UI/API, support GitHub, site, crédits/licence ; bouton “i” → dépendances/licences listées.


## `/dashboard` — Dashboard Lite

- Version lecture seule, plein écran.
- Affiche :
    - Statuts du système.
    - Mode Autocam.
    - Current/Next shot.
    - Bloc DIGAS pour l’état et le suivi média.
- Pensé pour l’affichage sur grand écran.


