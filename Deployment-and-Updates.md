# Deployment and Updates

This page provides a public operational guide for deploying and updating **Autocaster**.

It focuses on safe update practices and runtime validation, without exposing private source code details.

## Core Principle

When updating Autocaster, always keep **application files** separate from **persistent data**.

Persistent data should be preserved across updates.

Typical persistent data includes:

- system configuration
- users
- shows
- logs

## Persistent Data

In operational terms, the following data should not be overwritten during an update:

- `system.json`
- `users.json`
- show files
- log files or log directory

If these files are replaced carelessly, the deployment may lose configuration or operational history.

## Backup Before Every Update

Before updating Autocaster, always create a backup of persistent data.

Recommended backup targets include:

- system configuration
- user database or user file
- all shows
- logs if they are useful for audit or troubleshooting

This should be done before:

- a version update
- a deployment migration
- a configuration schema change

## Version Visibility

Autocaster can expose version information in the UI and API.

Operationally, this is useful for:

- support requests
- deployment validation
- confirming which build is currently running

If your deployment process supports it, make sure version metadata is injected consistently into:

- the API/runtime side
- the UI/build side

## Deployment Models

Autocaster can be deployed in different ways depending on the target environment.

Typical operational approaches include:

- containerized deployment
- service-based deployment on a host machine
- separated static UI and backend deployment

The right option depends on the operational context, but the update principles remain the same.

## Recommended Update Workflow

A safe update workflow usually looks like this:

1. back up persistent data
2. stop or isolate the running service if required
3. deploy the new application files
4. preserve or remount the persistent data
5. restart the service
6. validate runtime behavior

## Post-Update Validation Checklist

After an update, check:

- the web UI opens correctly
- login works
- the expected version is visible
- the active configuration is still present
- users are still present
- shows are still present
- the expected show can be loaded
- TriCaster communication still works
- macros are still available
- dashboard state is coherent
- DIGAS behaves correctly if used
- Trigger In still works if used
- logs are being written normally

## Protecting Production Data

When updating production systems:

- do not overwrite `system.json`
- do not overwrite `users.json`
- do not overwrite show data
- do not delete logs unless there is an explicit reason

The safest approach is to mount or map persistent data outside the application bundle.

## Container-Based Deployment

In a container-based deployment, the recommended approach is:

- keep the application image disposable
- keep configuration and operational data in volumes or mounted paths
- rebuild or replace the application image without touching persistent data

Typical validation after container update:

- the container starts
- the UI is reachable
- persistent data is still present
- TriCaster communication is restored

## Host / Service-Based Deployment

In a host-based deployment, the recommended approach is:

- keep the application files in a dedicated folder
- keep persistent data in a separate dedicated folder
- link or map persistent data into the runtime paths
- restart the service after the update

Typical validation after service restart:

- the service is running
- the web interface is reachable
- the expected data is still available
- logs confirm a healthy startup

## Switching To DIGAS Copy And Consume

Before enabling the new DIGAS workflow:

1. Disable DIGAS and save the configuration before replacing the application files.
2. Stop the service and back up the application, persistent data and any `digas-inbox` queue.
3. Coordinate shutdown of an older XML copy loop; keep external archive retention/purge policy in place.
4. Apply the offline update to the existing installation, preserving configuration and data. This feature
   requires no additional XML packages or Internet download on the target machine.
5. Restart with DIGAS still disabled. Configure the full XML filenames and optional **Archive folder A / B**,
   then save. Empty archive folders still allow internal capture and source deletion once DIGAS is enabled.
6. Confirm the service-account access rights. If a new group grants access, renew the service logon before testing.
7. Enable DIGAS at the agreed test time, using detailed logging for initial validation.
8. Verify several deposits: local copy, optional `sav` verification, source deletion, and expected live behavior
   after the initial baseline. Download diagnostics, then disable detailed logging after validation.

The first XML initializes change detection without executing actions. Interrupted commands are not
replayed automatically after a restart. Keep pending receipts during rollback and coordinate any return
to an older copy script with the administrator.

See [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration) and
[Troubleshooting](https://github.com/nicolemachino/autocaster-support/wiki/Troubleshooting#digas-copy-archive-or-deletion-fails).

## Static UI / Split Deployment

Some environments may serve the UI separately from the backend.

In that case, verify:

- the UI matches the backend version expectations
- API calls still reach the backend correctly
- any cross-origin or routing configuration still works

## Update Risks To Watch

Typical update risks include:

- losing persistent configuration
- missing version metadata
- missing runtime dependencies
- broken TriCaster connectivity after network or config changes
- changed macro availability
- DIGAS path or behavior changes
- dashboard capture/browser dependency issues

## Recommended Staging Practice

If possible, validate updates in a staging or test environment before production rollout.

A good staging validation includes:

- loading representative shows
- checking TriCaster connectivity
- verifying Trigger In
- verifying DIGAS workflows
- checking logs and diagnostics

## Operational Recovery Advice

If an update fails:

- restore the last known-good persistent data if needed
- restore the previous application build if available
- inspect logs before making further changes
- confirm whether the issue is configuration-related or build-related

## Information To Keep For Support

When asking for update-related support, it is useful to provide:

- current version
- target version
- deployment model
- whether persistent data was preserved
- whether the issue affects UI, TriCaster, DIGAS, Trigger In, or dashboard capture
- relevant log excerpts

## Related Pages

For follow-up, continue with:

- [Dashboard and Diagnostics](https://github.com/nicolemachino/autocaster-support/wiki/Dashboard-and-Diagnostics)
- [Troubleshooting](https://github.com/nicolemachino/autocaster-support/wiki/Troubleshooting)
- [Trigger In API](https://github.com/nicolemachino/autocaster-support/wiki/Trigger-In-API)
- [DIGAS Integration](https://github.com/nicolemachino/autocaster-support/wiki/DIGAS-Integration)
