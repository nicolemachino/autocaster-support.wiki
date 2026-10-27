# Troubleshooting

This page provides a practical troubleshooting guide for common **Autocaster** operational problems.

When possible, diagnose issues in this order:

1. check the Dashboard
2. confirm the active show and current mode
3. verify TriCaster connectivity
4. review recent diagnostics
5. download logs if more detail is needed

## TriCaster Is Unreachable

### Symptoms

- TriCaster status is in error
- HTTP communication fails
- audio or tally does not connect
- dashboard shows a TriCaster-related error

### What To Check

- TriCaster host/IP is correct
- network path between Autocaster and TriCaster is working
- TriCaster services are reachable
- the configured ports are correct
- the TriCaster itself is healthy

### Common Causes

- wrong host or IP
- wrong port
- network interruption
- TriCaster not running or not reachable
- DNS/hostname issue

## TriCaster HTTP Error

### Symptoms

- operations involving macros or HTTP actions fail
- dashboard reports a readable TriCaster HTTP error

### Typical Causes

- connection refused
- timeout
- address not found
- authentication problem
- permission problem
- server-side TriCaster error

### What To Do

- verify network connectivity
- verify the configured host and port
- confirm the target TriCaster API is reachable
- confirm any required access rights or credentials
- retry after confirming TriCaster health

## Audio Or Tally WebSocket Not Connected

### Symptoms

- microphone activity is not reflected correctly
- tally-related behavior is incomplete
- dashboard shows degraded TriCaster state

### What To Check

- TriCaster WebSocket-related settings
- network stability
- whether TriCaster is exposing the expected live endpoints
- whether only one channel failed or both failed

### Impact

- microphone-driven logic may become unreliable
- live status may be incomplete
- Autocam may move into an error or degraded state

## Macros Are Missing

### Symptoms

- expected presets or macros do not appear
- the show reports missing macros
- Autocam refuses or degrades behavior because required macros are unavailable

### What To Check

- refresh the macro list
- confirm the expected macros exist in TriCaster
- confirm the show references the correct macro names
- confirm naming did not change on the TriCaster side

### Common Causes

- macro renamed in TriCaster
- macro deleted in TriCaster
- show references an outdated macro name
- macro list not refreshed after a TriCaster-side change

## Show Uses Invalid Cameras Or Macros

### Symptoms

- show cannot be used as expected
- errors appear after loading a show
- some shots never work

### What To Check

- the show does not reference cameras beyond the current configured camera count
- the show uses valid preset or macro names
- the current TriCaster setup still matches the show assumptions

## `SHOW_LOAD` Is Refused

### Symptoms

- a Trigger In `SHOW_LOAD` request fails
- DIGAS-triggered show load does not happen

### Important Rule

`SHOW_LOAD` is blocked while Autocam is `ON`.

It is only allowed when Autocam is:

- `OFF`
- `PAUSE`
- `FREEZE`
- `SPECIAL`

### What To Check

- current Autocam mode
- requested show ID
- whether the target show exists
- whether the request came from Trigger In or DIGAS

## Trigger In Does Not Work

### Symptoms

- calling the expected trigger path has no visible effect
- an external control system cannot drive Autocaster

### What To Check

- trigger server is running
- correct host and port are used
- trigger path is correct
- trigger is enabled in configuration
- required `value` parameter is provided for `DYNAMISM`, `DIGAS_ENABLE`, or `SHOW_LOAD`
- the target runtime state allows the action

### Common Causes

- wrong path
- wrong port
- disabled trigger
- missing parameter
- invalid show ID
- Autocam mode blocking the requested action

## DIGAS Copy, Archive Or Deletion Fails

Export **Download DIGAS diagnostics** and inspect the latest operation timestamps and receipt, rather
than treating old retained entries as proof of a current access failure.

| Symptom | What to check |
| --- | --- |
| `EPERM` / `EACCES` with `open` in `sav` | Service-account access to create/write/read that archive; existing-file permissions and open handles |
| `EPERM` with `unlink` on the incoming XML | Delete rights on the actual Digas-created XML and its directory; producer locks/sharing modes |
| `mkdir` refused for an archive path | Confirm the configured path exists and is reachable under the service account; current versions try the final file directly before creating missing folders |
| Source absent between deposits | Normal after consumption; diagnostic observation is `Waiting for XML` |
| `archiveVerified: true` and `sourceDisposition: "removed"` | The archive was read back successfully and the matching source was removed for that receipt |
| `Startup baseline (no actions)` | Normal first input after initialization; it arms change detection without firing commands |
| Recovery or context-change hold | Old commands were not replayed; inspect the retained receipt in diagnostics |
| Queue full | Pending/interrupted records are preserved; review them before releasing queue slots |

If IT adds the service account to an access group, coordinate a service restart or new logon before
retesting. Check the exact **Log On** account, both share and filesystem permissions, and existing XML
ACLs. Do not assume your Explorer session or the old copy script uses the same account.

A blank **Archive folder** does not disable input consumption or source deletion. An archive error keeps
the source pending; do not bypass a failed verification by treating the copy as complete. The source
check and deletion are not atomic, so producer publication behavior must also be validated.

See [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration) for the full lifecycle and safe recovery procedure.

## DIGAS Does Not React

### Symptoms

- expected XML-driven actions never occur
- dashboard DIGAS data looks inactive or wrong

### What To Check

- DIGAS is enabled live
- the XML source path is correct
- the show is using the intended XML source (`A` or `B`)
- the XML content is actually changing
- the configured tag matches the expected XML content
- any value filter is correct
- the slot type is the intended one

### Common Causes

- wrong XML source selected
- wrong XML path
- DIGAS disabled
- XML content not changing
- tag mismatch
- filter mismatch

## DIGAS Show Load Or Action Is Wrong

### Symptoms

- the wrong action is triggered from DIGAS
- a show load is expected but does not happen
- a DIGAS slot appears to match the wrong content

### What To Check

- target tag
- value filter
- slot type
- selected show-level XML source
- runtime mode if show loading is involved

## Thumbnail Retrieval Does Not Work

### Symptoms

- expected DIGAS thumbnail does not appear
- the wrong image is selected
- no image reaches the downstream workflow

### What To Check

- XML matching logic
- extracted identifier or token
- thumbnail URL or source path
- any fixed filename behavior
- downstream TriCaster or display path

### Common Causes

- wrong XML match
- wrong token extraction assumption
- unreachable image source
- filename mismatch

## Dashboard Lite Does Not Load Correctly

### Symptoms

- `/dashboard` does not show the expected status view
- the page is incomplete or unavailable

### What To Check

- the main application is running
- the correct host and port are used
- the UI is reachable in general
- any reverse proxy or routing still points to the correct application

## Dashboard Buffer Capture Fails

### Symptoms

- expected `dashboard.jpg` is not produced
- image is not updated
- no dashboard image reaches TriCaster

### What To Check

- dashboard buffer is enabled
- the capture path or local/shared path is correct
- the target buffer settings are correct
- browser/runtime dependencies required for capture are available
- the maximum FPS setting is not misleading your expectations

### Common Causes

- dashboard buffer disabled
- missing browser dependency
- wrong local/shared path
- TriCaster upload or buffer target mismatch

## Recent Diagnostics Show Old Errors

### Symptoms

- an old error remains visible even though the problem is gone

### What To Check

- whether the issue is historical rather than current
- whether recent diagnostics should be cleared after validation
- whether new logs indicate that the problem is resolved

## Version Is Missing Or Shows `unknown`

### Symptoms

- support cannot identify the running version clearly
- UI or API version display is missing or unclear

### What To Check

- whether version metadata was injected during build or deployment
- whether the deployment process preserved version-related metadata
- whether the runtime environment can still resolve build/version information

## Login Fails

### Symptoms

- valid-looking credentials are rejected
- the login page is reachable but access is denied

### What To Check

- username and password
- whether the user exists
- whether the correct environment is being accessed
- whether the service is healthy

## Logs Are Missing Or Not Useful

### Symptoms

- expected logs are not available
- recent events are not visible in logs

### What To Check

- log retention settings
- current log file availability
- whether the issue happened before or after the current log session began
- whether diagnostics contain a shorter history of the event

## Recommended Support Package

If you need help from support, try to provide:

- current version
- active show ID
- current Autocam mode
- whether DIGAS is involved
- whether Trigger In is involved
- whether dashboard buffer is involved
- screenshots of the Dashboard if relevant
- recent diagnostics
- exported logs

## Related Pages

For more detail, continue with:

- [Dashboard and Diagnostics](https://github.com/nicolemachino/autocaster-support/wiki/Dashboard-and-Diagnostics)
- [Trigger In API](https://github.com/nicolemachino/autocaster-support/wiki/Trigger-In-API)
- [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration)
- [Deployment and Updates](https://github.com/nicolemachino/autocaster-support/wiki/Deployment-and-Updates)
