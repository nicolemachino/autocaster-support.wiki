# Dashboard and Diagnostics

This page describes the live monitoring, dashboard, and diagnostics features available in **Autocaster**.

These features are intended to help operators and support users understand the current runtime state and quickly identify problems.

## Main Dashboard

The main Dashboard is the central live monitoring view of Autocaster.

![Autocaster main dashboard](images/dashboard-main.png)

It is designed to provide immediate visibility into:

- current system health
- active show
- Autocam runtime state
- TriCaster connectivity
- DIGAS status
- current shot
- next shot
- microphone activity
- recent runtime issues

## Operational Controls

Depending on permissions and deployment, the Dashboard can provide live controls such as:

- `START`
- `STOP`
- `PAUSE`
- `RESUME`
- `FREEZE`
- live dynamism changes
- live DIGAS enable / disable

These controls are intended for live operation and should be tested before production use.

## Current And Next Shot Visibility

The Dashboard provides visibility into:

- the current shot
- the next predicted or selected shot

This is useful for:

- understanding ongoing automatic decisions
- checking whether live behavior matches editorial expectations
- diagnosing unexpected shot selection

## Microphone Visibility

The Dashboard and related views expose live microphone-related status so users can verify that:

- microphones are detected
- the right speaker is being considered
- listening / present / absent behavior is coherent

This is especially useful when investigating why a specific shot was or was not selected.

## DIGAS Visibility

When DIGAS is enabled and configured, the Dashboard can show DIGAS-related operational information.

This can include:

- DIGAS enabled/disabled state
- XML-driven dashboard information
- compact live DIGAS-related content

This helps determine whether external XML input is being reflected correctly during live operation.

## DIGAS Copy And Archive Diagnostics

Under **Tricaster & API → DIGAS**, **Detailed DIGAS logging** takes effect immediately, and
**Download DIGAS diagnostics** exports runtime/input information, queue states, recent intake events
and at most the latest **2,000 DIGAS log lines**. Older log lines are excluded from that JSON export;
structured receipt metadata means the formatted JSON itself may contain more than 2,000 lines.
This export limit does not change general log-file retention or impose a size cap on the log on disk.

For an archive, inspect `archivePath` and `archiveVerified: true`: Autocaster read the final file back and
matched its fingerprint against the local snapshot. `sourceDisposition: "removed"` confirms subsequent
source removal, and `Processed` confirms completion of immediate processing. Timed macro callbacks
have their own later log entries. Verification is evidence at copy time, not a permanent file-presence check.

This check uses the Windows service's account, so it can confirm a configured `sav` copy even when the
browser user's Windows session cannot browse that share. **View XML A/B** and **Validate XML A/B** show
the source or the latest local copy; they do not browse archived files.

Normal DIGAS status retains its indicator without a waiting sentence or historical review summary.
Known restart/context holds remain available in the JSON, without being presented repeatedly as fresh
errors. Actual acquisition/deletion failures and action failures remain visible. Share reports privately
or redact internal paths, accounts and content before opening a public support issue.

See [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration) for the optional archive fields and recovery behavior.

## Dashboard Lite

Autocaster also provides a simplified fullscreen page at:

- `/dashboard`

![Autocaster Dashboard Lite](images/dashboard-lite.png)

This page is intended for:

- control rooms
- fullscreen monitoring
- multiview displays
- confidence monitoring

Dashboard Lite focuses on concise operational visibility rather than configuration.

Typical displayed information includes:

- API status
- TriCaster status
- Autocam status
- DIGAS status
- current mode
- current shot
- next shot
- compact DIGAS information

## Runtime Error Visibility

Autocaster includes runtime diagnostics intended to surface recent support-relevant problems.

These diagnostics can help identify issues such as:

- TriCaster HTTP failures
- TriCaster audio or tally connection problems
- DIGAS errors
- Autocam runtime errors
- dashboard capture or buffer problems

The goal is to make recent failures visible without requiring immediate deep log inspection.

## Friendly Error Reporting

Autocaster exposes support-oriented error information for several runtime problems.

In particular, TriCaster-related HTTP errors may be presented in a more readable form to help users identify likely causes such as:

- connection refused
- timeout
- address not found
- authentication failure
- permission failure
- server-side error

This is useful for first-level support and faster diagnosis.

## Logs

Autocaster maintains runtime logs to support troubleshooting.

![Logs and diagnostics](images/logs-diagnostics.png)

Operationally, logs can help investigate:

- application startup
- API activity
- Trigger In activity
- Autocam state changes
- DIGAS activity
- dashboard buffer issues
- missing macros
- service-level problems

Depending on permissions, the UI can provide actions such as:

- viewing log information
- downloading the current log file
- clearing the current log file
- configuring log retention

## Recent Diagnostics

Autocaster can also keep a recent set of support-oriented dashboard diagnostics.

These are intended to give a quick view of recent important issues without forcing operators to search through the full log immediately.

This is useful when:

- a live issue occurred recently
- the operator needs a short error history
- support needs a first summary before asking for full logs

## Clearing Diagnostics

Depending on permissions, recent diagnostic items can be cleared from the UI.

This is useful after:

- acknowledging an issue
- finishing a test cycle
- confirming that a past error is no longer relevant

## Dashboard To TriCaster Buffer

Autocaster can generate a dashboard image for use in a TriCaster buffer workflow.

This allows the system to expose a visual operational dashboard inside a TriCaster-related display path.

Typical behavior includes:

- capturing a dashboard image
- limiting update frequency
- sending the image to TriCaster or copying it locally/shared depending on configuration

## Dashboard Image Workflow

Operationally, dashboard buffer behavior can involve:

- capturing a `dashboard.jpg`
- throttling updates using a configured maximum FPS
- optionally sending the image to TriCaster
- optionally copying the image to a local or shared folder

This is useful when a visual confidence or status page must be available inside the production environment.

## Common Dashboard / Diagnostics Use Cases

Typical reasons to use these views include:

- confirming that Autocam is operating normally
- understanding why a shot changed
- checking whether DIGAS is active
- verifying that TriCaster communication is healthy
- confirming whether a problem is current or historical
- collecting logs for support
- making a dashboard visible inside a TriCaster ecosystem

## Common Problems

Frequent dashboard and diagnostics issues include:

- no current shot visibility because live state is incomplete
- TriCaster communication errors
- DIGAS data not appearing because DIGAS is disabled or misconfigured
- dashboard image capture failing because browser/runtime dependencies are missing
- expected dashboard buffer image not reaching TriCaster
- outdated diagnostic entries causing confusion after a problem has already been resolved

## Recommended Support Workflow

When diagnosing a live issue, a good order is:

1. check the Dashboard state
2. verify TriCaster status
3. verify active show and mode
4. review DIGAS state if relevant
5. inspect recent diagnostics
6. download logs if more detail is needed

## Related Pages

For more detail, continue with:

- [Web Interface](https://github.com/nicolemachino/autocaster-support/wiki/Web-Interface)
- [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration)
- [Trigger In API](https://github.com/nicolemachino/autocaster-support/wiki/Trigger-In-API)
- [Troubleshooting](https://github.com/nicolemachino/autocaster-support/wiki/Troubleshooting)
