# Changelog

This page tracks public-facing support and operational changes for **Autocaster**.

It is intended to summarize notable functional changes that matter to operators, administrators, and support users.

It is not a complete internal commit history.

## Recent Updates

### 2026-10-27 — DIGAS XML consumption and optional archives

- Incoming source A/B XML files are copied locally and consumed after verification, without source renaming.
- Added independent optional **Archive folder A / B** settings; an empty folder disables only SAV copies.
- Archives are written directly under their final filename and read back for fingerprint verification.
- Archive names use the source basename and modification time in Europe/Zurich, including milliseconds.
- Added persistent local receipts, bounded queues and recovery without automatic replay of old on-air actions.
- Added live detailed DIGAS logging and a downloadable JSON diagnostic with at most 2,000 DIGAS log lines.
- Healthy status remains compact; historical recovery/context holds remain in diagnostics rather than being repeatedly shown as fresh errors.
- Documented Windows service-account permissions and the need to renew the service logon after group-membership changes.
- The update adds no XML runtime dependencies to an existing installation.

See [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration) for configuration, verification and concurrency limits.

### 2026-04-30 support wiki refresh

The public support wiki has been refreshed to reflect the current operational surface:

- updated web interface documentation
- updated Trigger In, DIGAS, dashboard, diagnostics, deployment, FAQ, and troubleshooting pages
- added screenshots for the main Dashboard, Dashboard Lite, Show / AutoCam, TriCaster / API, Logs, and Service views
- expanded concept coverage for all current shot types, mic plan slots, beauty slots, conditional beauty, DIGAS slot counts, and presence-token behavior

### Runtime diagnostics and support visibility

Recent versions include improved support-oriented diagnostics, including:

- better visibility of recent runtime issues
- dashboard-oriented recent error tracking
- easier access to recent support-relevant failures

### Friendlier TriCaster error reporting

TriCaster HTTP-related failures are now easier to interpret operationally.

Examples of errors that may now be surfaced more clearly include:

- connection refused
- timeout
- address not found
- authentication issues
- permission issues
- server-side errors

### DIGAS source A/B support

Autocaster now supports:

- two configurable DIGAS XML sources
- show-level selection of XML source `A` or `B`

This makes it easier to support multiple editorial or operational XML workflows.

### Live DIGAS enable / disable

DIGAS can now be enabled or disabled live through:

- the Dashboard
- Trigger In using `DIGAS_ENABLE`

This improves operational flexibility during production.

### Trigger In additions

The Trigger In API now includes additional support-visible capabilities such as:

- `DYNAMISM`
- `DIGAS_ENABLE`
- `SHOW_LOAD`

These additions make it easier to integrate Autocaster with external control systems and workflows.

### `SHOW_LOAD` runtime protection

Show loading is protected during live automatic operation.

`SHOW_LOAD` is rejected while Autocam is `ON`, and is only allowed in safe runtime modes such as:

- `OFF`
- `PAUSE`
- `FREEZE`
- `SPECIAL`

### DIGAS show loading support

DIGAS workflows can now participate in show-loading behavior when properly configured and when runtime state allows it.

### Expanded DIGAS slot coverage

Recent versions expand DIGAS-facing workflow coverage, including support-oriented improvements around:

- macro slot usage
- dashboard info slots
- show-load slots
- thumbnail-related behavior

### Dashboard Lite and dashboard-driven workflows

The simplified `/dashboard` view remains an important operational tool and is now better aligned with current live monitoring workflows.

This supports:

- fullscreen confidence monitoring
- control-room visibility
- dashboard-to-buffer workflows

### Dashboard image / buffer workflow improvements

Recent versions improve the ability to use a dashboard image in TriCaster-related workflows, including:

- dashboard image generation
- throttled update behavior
- routing to TriCaster buffer workflows
- local/shared copy workflows depending on configuration

### Conditional beauty behavior

Recent versions include improved beauty-related workflow support, including conditional beauty behavior for more flexible editorial pacing.

### Dynamism-driven behavior

Autocaster now exposes stronger support for live **dynamism** control and related timing/editorial pacing behavior.

This makes it easier to adapt the directing rhythm to different production contexts.

### Version reporting improvements

Recent versions improve visible version reporting in the UI/API and deployment workflow, making support and validation easier.

## Notes

When reporting an issue, it is helpful to mention:

- the version currently displayed by your deployment
- whether the issue appeared after an update
- whether the issue involves DIGAS, Trigger In, dashboard buffer, or TriCaster connectivity

## Related Pages

For operational details, continue with:

- [Getting Started](https://github.com/nicolemachino/autocaster-support/wiki/Getting-Started)
- [Dashboard and Diagnostics](https://github.com/nicolemachino/autocaster-support/wiki/Dashboard-and-Diagnostics)
- [Trigger In API](https://github.com/nicolemachino/autocaster-support/wiki/Trigger-In-API)
- [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration)
- [Troubleshooting](https://github.com/nicolemachino/autocaster-support/wiki/Troubleshooting)
