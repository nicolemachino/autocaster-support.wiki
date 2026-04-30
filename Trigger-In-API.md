# Trigger In API

This page documents the public operational behavior of the **Autocaster Trigger In API**.

The Trigger In API allows external systems to send simple HTTP commands to Autocaster for live control and workflow integration.

## Purpose

The Trigger In API is intended for integrations such as:

- control systems
- newsroom workflows
- automation systems
- external dashboards
- custom operational shortcuts

It provides a lightweight way to trigger Autocaster actions without exposing internal implementation details.

## General Format

The Trigger In API is based on HTTP requests using trigger paths configured in Autocaster.

Typical format:

```text
GET /trigger/<name>
```

In many deployments, the trigger server runs on its own port.

Example:

```text
http://127.0.0.1:4001/trigger/start
```

The exact host, port, and path depend on your deployment and Trigger In configuration.

## Main Trigger Categories

Autocaster supports two broad Trigger In families:

- action triggers
- event triggers

### Action triggers

Action triggers directly change runtime behavior.

### Event triggers

Event triggers publish events that can be consumed by editorial scenario logic, especially special scenarios.

## Standard Action Triggers

The standard public trigger set includes:

- `START`
- `STOP`
- `PAUSE`
- `RESUME`
- `FREEZE`
- `DYNAMISM`
- `DIGAS_ENABLE`
- `SHOW_LOAD`

The exact path for each trigger is configurable in the UI.

Typical default examples are:

- `/trigger/start`
- `/trigger/stop`
- `/trigger/pause`
- `/trigger/resume`
- `/trigger/freeze`
- `/trigger/dynamism`
- `/trigger/digas-enable`
- `/trigger/show-load`

## Action Trigger Behavior

### `START`

Starts or enables Autocam behavior.

Typical use:

- begin automatic shot selection

### `STOP`

Stops Autocam behavior.

Typical use:

- end automatic operation

### `PAUSE`

Temporarily pauses live automatic behavior.

Typical use:

- suspend automatic switching without fully stopping the system

### `RESUME`

Resumes Autocam behavior after a pause.

### `FREEZE`

Freezes the current automatic behavior for the configured freeze duration or according to show logic.

Typical use:

- temporarily hold the current editorial result

### `DYNAMISM`

Changes the live dynamism level.

Expected parameter:

- `value=0..5`

Example:

```text
GET /trigger/dynamism?value=3
```

Operational note:

- without a valid `value`, the behavior depends on deployment and may simply report the current state rather than changing it

### `DIGAS_ENABLE`

Enables or disables DIGAS live.

Expected parameter:

- `value=true`
- `value=false`
- `value=1`
- `value=0`

Example:

```text
GET /trigger/digas-enable?value=true
```

Typical use:

- temporarily disable DIGAS-driven actions during live operation

### `SHOW_LOAD`

Loads or activates a show by its show ID.

Expected parameter:

- `value=<show_id>`

Example:

```text
GET /trigger/show-load?value=morning_show_0001
```

Important restriction:

- `SHOW_LOAD` is **rejected while Autocam is `ON`**
- it is allowed when Autocam is `OFF`, `PAUSE`, `FREEZE`, or `SPECIAL`

This restriction exists to reduce unsafe live show switching.

## Event Triggers

Autocaster also supports external event triggers.

These are intended to publish external workflow events that can be consumed by:

- special scenarios
- editorial workflow logic
- trigger-driven transitions

The public event slot family is typically represented as:

- `EVENT_EXT_1`
- `EVENT_EXT_2`
- `EVENT_EXT_3`
- `EVENT_EXT_4`
- `EVENT_EXT_5`
- `EVENT_EXT_6`
- `EVENT_EXT_7`
- `EVENT_EXT_8`

The actual HTTP paths for these events are configurable.

## Internal Event Concepts

Autocaster also uses engine-related events internally.

Examples include:

- `EVT_ON_MIC_SPEAKING`
- `EVT_ALL_MIC_ABSENT`
- `EVT_ALL_MIC_ABSENT_TIMER`
- `EVT_ALL_MIC_LISTENING`
- `EVT_ALL_MIC_LISTENING_TIMER`
- `EVT_ON_START`
- `EVT_ON_PAUSE`
- `EVT_ON_RESUME`
- `EVT_ON_STOP`
- `EVT_ON_FREEZE_TIMEOUT`
- `EVT_ON_EVENT_TIMEOUT`
- `EVT_NEVER_END`
- `ONE_SHOT` for special scenario OUT behavior

These are important mainly because special scenarios and DIGAS mappings may rely on them.

## Trigger Path Configuration

Trigger paths are configured in the Autocaster UI.

Operational notes:

- an empty path usually means that the trigger is disabled
- the path and method are part of the system configuration
- deployments may customize paths to fit their own control environment

## Typical Usage Examples

### Start Autocam

```text
GET /trigger/start
```

### Pause Autocam

```text
GET /trigger/pause
```

### Resume Autocam

```text
GET /trigger/resume
```

### Freeze Current Behavior

```text
GET /trigger/freeze
```

### Change Dynamism

```text
GET /trigger/dynamism?value=4
```

### Disable DIGAS

```text
GET /trigger/digas-enable?value=false
```

### Load A Show

```text
GET /trigger/show-load?value=evening_news_0003
```

## Presence Token Visibility

The main status API exposes microphone presence tokens as part of the runtime status:

```text
GET /api/status
```

Typical presence token values include:

- `speaking`
- `listening`
- `muted`
- `absent`

Some deployments may also expose a Trigger In route such as `/trigger/get_attendance_token` if it has been configured explicitly. Treat that as deployment-specific rather than guaranteed by default.

## Operational Recommendations

When integrating with Trigger In:

- keep trigger paths explicit and documented
- avoid unsafe show-loading during active automatic operation
- validate trigger behavior before live production
- make sure external systems send valid parameter values
- keep a record of the configured trigger routes used in production

## Troubleshooting

If Trigger In does not behave as expected, verify:

- the trigger server is running
- the expected host and port are correct
- the configured path is correct
- the trigger is enabled
- the required parameter is present for `DYNAMISM`, `DIGAS_ENABLE`, or `SHOW_LOAD`
- the target show ID exists for `SHOW_LOAD`
- Autocam is not in a state that blocks the requested action

If needed, continue with:

- [Troubleshooting](../../wiki/Troubleshooting)
- [DIGAS Integration](../../wiki/DIGAS-Integration)
- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)
