# Vue d’ensemble rapide
- **Stack** : API Node.js/TypeScript + UI React/Vite, protocoles TriCaster (WebSocket audio/tally, HTTP macros/framebuffers), Trigger In HTTP (GET), parsing XML DIGAS.
- **Rôle** : réalisation automatique (sélection caméra/preset) selon activité micros, poids, timers, scénarios SPECIAL IN/OUT, plans beauty & groupes.
- **Données persistantes** : `apps/api/data/system.json`, `apps/api/data/users.json`, `apps/api/data/shows/*.json`, logs `apps/api/logs/`.
- **Version** : `GIT_COMMIT` (API) ; `VITE_GIT_DESCRIBE` ou `VITE_GIT_COMMIT` (UI, sinon `dev`).
- **Modes Autocam** : ON / OFF / PAUSE / FREEZE / SPECIAL.

# Utilisation

L’application Autocaster UI propose plusieurs modes et pages :

## Lancer l’application

- Pour démarrer, utilises la commande :
    ```bash
    npm run dev
    ```
- L’interface principale est disponible par défaut sur `http://localhost:5173` (ou autre port précisé).

## Navigation

- **Page principale (`/`):**
  - Connexion utilisateur
  - Accès aux onglets : Dashboard, Show, TriCaster, Users, Logs
- **Dashboard Lite (`/dashboard`):**
  - Version en lecture seule, plein écran.
  - Affiche : statuts systèmes, mode Autocam, Current/Next Shot, bloc DIGAS.

La navigation se fait soit par les onglets de l’app principale, soit par accès direct à l’URL.

## API (HTTP REST + SSE)
- **Auth** : `POST /api/auth/login { username, password }` → `{ username, role }`.
- **Status** : `GET /api/status` (payload complet) ; `GET /api/status/stream` (SSE `status`, `mic-levels`).
- **Autocam** : `POST /api/status/autocam-mode { mode }` (refus ON si aucun show chargé).
- **Shows** : `GET /api/shows`; `GET /api/shows/:id`; `POST /api/shows/:id` (save) ; `POST /api/shows/:id/activate`; `DELETE /api/shows/:id`.
- **Config système** : `GET/POST/PATCH /api/config/system` (TriCaster, triggers, digas, dashboardBuffer, macrosOnAir, micThresholds, planTimings, logs, datalink).
- **TriCaster** : `GET /api/tricaster/macros?excludeSystemMacros=1|0` ; `GET /api/tricaster/macros/refresh`.
- **Triggers API** : `GET/POST/PUT/DELETE /api/api-triggers` (label, method, path `/trigger/...`, type `event|action`).
- **Trigger server** : `GET /api/trigger-server/status` ; `POST /start|/stop|/restart`.
- **Trigger In externe** : `GET /trigger/<name>` (actions Autocam ou events `EVT_EXT_*` selon mapping config) ; endpoint présence `GET /trigger/get_attendance_token`.
- **DIGAS** : `POST /api/digas/validate { xmlPath }` (5 MB max, séquences past/present/future).
- **Logs** : `GET /api/logs`, `GET /api/logs/download`, `DELETE /api/logs`, `POST /api/logs/settings { maxFiles }`.
- **Users** : `GET /api/users`; `POST /api/users`; `DELETE /api/users/:username`; `PATCH /api/users/:username/password`.
- **Admin** : `POST /api/admin/shutdown` (arrêt process UI+API).

## Points d’attention / subtilités
- **Macros manquantes** : statut Autocam passe en erreur si un show référence des macros absentes du TriCaster ; UI affiche “missing”/NONE.
- **PlanType** : FIXE force preset NONE (hors specials) ; SEMI-FIXE = délai PTZ au premier passage sur la caméra, FIXE ensuite jusqu’à un nouveau PTZ (“déprime” la caméra).
- **Compteurs TriCaster** : dépassement mic/cam (show > config TriCaster) → statut Autocam error.
- **Trigger server** : redémarre après sauvegarde config ; boutons start/stop/restart dans onglet Service.
- **Dashboard buffer** : max 1 fps, envoi conditionnel (hash), capture Playwright ; path configurable.
- **Datalink statut** : clé configurable (def `autocaster_state`) poussée à chaque changement de mode.
- **DIGAS** : tags mappables vers actions (Autocam, event, macro, datalink, thumbnail) ; XML limité à 5 MB.
