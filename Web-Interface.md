# Web Interface

This page describes the main areas of the **Autocaster** web interface from an operational point of view.

The exact layout may evolve over time, but the core functions described here reflect the current public behavior.

## Access And Roles

Autocaster supports at least two operational roles:

- `admin`
- `operator`

### `admin`

An admin user can manage the full application, including:

- operational controls
- show configuration
- TriCaster settings
- DIGAS settings
- Trigger In settings
- users
- logs
- service-level actions

### `operator`

An operator user is intended for live operation and limited workflow control.

Typical operator usage includes:

- viewing the main dashboard
- monitoring current and next shot
- controlling live operation within the permitted scope
- loading or operating shows depending on deployment policy

## Main Areas Of The UI

The web interface is organized around a few main operational areas:

- Dashboard
- Show Editor
- TriCaster / global settings
- DIGAS settings
- Users
- Logs
- Service / admin operations

## Dashboard

The Dashboard is the main live operation view.

![Autocaster main dashboard](images/dashboard-main.png)

It is used to monitor and control:

- active show
- Autocam mode
- TriCaster state
- DIGAS state
- current shot
- next shot
- microphone activity
- live runtime issues

Typical dashboard functions include:

- starting or stopping Autocam
- pausing or resuming live behavior
- freezing the current behavior
- changing live dynamism
- enabling or disabling DIGAS live

The Dashboard is intended to provide a quick operational understanding of the current system state.

## Dashboard Lite

Autocaster also exposes a simplified fullscreen page at:

- `/dashboard`

![Autocaster Dashboard Lite](images/dashboard-lite.png)

This view is intended for:

- control rooms
- multiviewers
- fullscreen confidence monitoring

Dashboard Lite focuses on operational visibility rather than editing.

Typical information shown there includes:

- API / TriCaster / Autocam / DIGAS status
- current mode
- current shot
- next shot
- compact DIGAS information

## Show Editor

The Show Editor is used to create, load, duplicate, modify, and delete shows.

![Show and Autocam configuration](images/show-autocam.png)

A show defines the editorial and technical logic of a production.

Typical editable sections include:

- microphones
- plan `A` and plan `B` per microphone
- camera assignments
- presets or macros
- shot types
- weights
- timing values
- groups
- beauty shots
- conditional beauty shots
- special scenarios
- dynamism-related settings
- DIGAS XML source selection

Typical show actions include:

- creating a new show
- renaming a show
- saving changes
- using **Save As**
- loading a different show
- deleting a show

Depending on the live state, some actions may be restricted or protected to avoid unsafe operational changes.

## TriCaster And Global Settings

The TriCaster / global settings area is used to configure system-wide behavior.

![TriCaster and Trigger In settings](images/tricaster-api.png)

Typical areas include:

- TriCaster host and connectivity settings
- microphone count
- camera count
- macro refresh behavior
- On Air macros
- Trigger In settings
- dashboard buffer settings
- status DataLink behavior
- global timing values

Typical operator or admin tasks in this area include:

- verifying TriCaster connectivity
- refreshing the macro list
- checking missing macros
- reviewing system-wide runtime settings

## DIGAS Settings

The DIGAS section is used when XML-based newsroom or automation integration is required.

Typical configuration areas include:

- XML source paths
- action slots
- event slots
- macro slots
- DataLink slots
- dashboard info slots
- show-load slots
- thumbnail configuration

The exact available slot count may evolve over time, but the current product supports multiple configurable DIGAS-driven behaviors.

## Trigger In Settings

The Trigger In area is used to configure how external HTTP commands are mapped to Autocaster actions or events.

This typically includes:

- action triggers
- event triggers
- path configuration
- method configuration
- trigger server settings

This is where users define or review the routes used by external systems.

## Users

The Users area is used to manage access to the Autocaster UI.

Typical actions include:

- listing users
- creating users
- deleting users
- changing passwords
- assigning the appropriate role

Because access control is operationally sensitive, user administration is generally reserved for admins.

## Logs

The Logs area is intended for troubleshooting and support.

![Logs and diagnostics](images/logs-diagnostics.png)

Typical functions include:

- viewing log information
- downloading the current log file
- clearing the current log file
- configuring log retention
- reviewing recent diagnostic errors
- clearing recent dashboard diagnostics

Logs are especially useful for diagnosing:

- startup failures
- TriCaster communication problems
- DIGAS issues
- missing macros
- dashboard capture or buffer errors

## Service And Admin Operations

Autocaster also includes administrative operations related to the running service.

![Service administration](images/service-admin.png)

Depending on deployment and permissions, these can include:

- viewing application version information
- viewing service state
- starting or stopping the trigger server
- restarting the trigger server
- stopping the whole application

These actions are intended for maintenance and support, not routine live operation.

## Typical Operational Workflow

A common UI workflow looks like this:

1. log in
2. verify TriCaster status
3. refresh macros if needed
4. load the correct show
5. verify Dashboard state
6. start or operate Autocam
7. monitor current / next shot and any errors
8. use logs and diagnostics if something fails

## Typical Configuration Workflow

A common configuration workflow looks like this:

1. open the Show Editor
2. adjust microphones, cameras, and presets
3. review groups, beauty, and special scenarios
4. save the show
5. verify required TriCaster macros exist
6. load and test the show
7. validate behavior on the Dashboard

## Operational Notes

When working in the UI, keep in mind:

- live control and configuration are not the same thing
- some actions may be blocked depending on the current Autocam mode
- missing macros should be resolved before live use
- Trigger In and DIGAS settings can influence live behavior significantly
- dashboard diagnostics are meant to surface recent problems quickly

## Related Pages

To go deeper, continue with:

- [Trigger In API](../../wiki/Trigger-In-API)
- [DIGAS Integration](../../wiki/DIGAS-Integration)
- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)
- [Troubleshooting](../../wiki/Troubleshooting)
