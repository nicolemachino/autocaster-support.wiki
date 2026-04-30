# DIGAS Integration

This page describes the public operational behavior of **DIGAS / XML integration** in Autocaster.

DIGAS integration allows Autocaster to monitor XML-based external data and react to changes through configurable actions, events, and related workflows.

## Purpose

DIGAS integration is intended for workflows where external XML content should influence live operation.

Typical use cases include:

- triggering Autocam actions
- publishing editorial events
- sending TriCaster macros
- updating DataLink values
- exposing dashboard information
- loading shows
- retrieving thumbnails

## XML Sources

Autocaster supports **two configurable XML sources**:

- source `A`
- source `B`

This allows a deployment to keep more than one XML input path available.

## Show-Level XML Source Selection

Each show can select which DIGAS XML source it uses:

- `A`
- `B`

This makes it possible for different productions or editorial setups to rely on different XML feeds without changing the whole system configuration.

## Change Detection Behavior

Autocaster reacts to DIGAS input based on XML change detection.

Operationally, this means:

- XML-driven actions are triggered when relevant content changes
- the system is designed to avoid repeatedly firing the same action without meaningful XML change

This behavior helps reduce duplicate or noisy triggering.

## DIGAS Slot Types

Autocaster supports several DIGAS-driven slot families.

These include:

- 2 action slots
- 8 event slots
- 16 macro slots
- 4 timed macro slots
- 8 DataLink slots
- 8 dashboard info slots
- 4 show-load slots
- 1 thumbnail configuration block

Each slot can target an XML item position or relation such as:

- `past`
- `present`
- `future`
- `past_but_not_present`
- `future_but_not_present`
- `present_but_not_past`
- `present_but_not_future`

## Action Slots

Action slots allow XML content to trigger direct Autocam actions such as:

- `START`
- `STOP`
- `PAUSE`
- `RESUME`
- `FREEZE`

These are used when DIGAS content should directly affect the Autocam runtime state.

## Event Slots

Event slots allow XML content to publish events instead of directly changing Autocam state.

These events are useful when the XML source should drive:

- special scenarios
- editorial workflow transitions
- event-based logic instead of immediate runtime commands

## Macro Slots

Macro slots allow DIGAS-detected content to trigger TriCaster macros.

This is useful for workflows where XML content should cause a TriCaster-side action without directly changing the Autocam mode.

## Timed Macro Slots

Timed macro slots allow DIGAS content to trigger a macro-in and macro-out style workflow with configurable timers.

This is useful when XML content should open or close a TriCaster-side state after a controlled delay.

## DataLink Slots

DataLink slots allow DIGAS content to update TriCaster DataLink values.

This can be useful for:

- exposing external metadata to TriCaster
- driving templates or graphics
- synchronizing simple values into a production workflow

## Dashboard Info Slots

Dashboard info slots are used to expose compact DIGAS-driven information in the UI.

These values can appear in the dashboard so operators can monitor external XML context during live operation.

## Show-Load Slots

Autocaster can use DIGAS content to load a show when the configured conditions match.

Operationally, this is useful when XML content should select the active show automatically.

Important note:

- show loading is still subject to runtime safety rules
- if live mode blocks show loading, the load request may be refused

## Thumbnail Mode

Autocaster can also use DIGAS content to retrieve or build thumbnail-related behavior.

This is intended for workflows where XML content identifies a visual asset that should be displayed or forwarded.

Depending on configuration, thumbnail logic may include:

- extracting an identifier from XML content
- building an image URL
- sending the image toward a TriCaster-related workflow
- using a fixed or predictable filename strategy

## Matching Logic

DIGAS slots rely on XML matching rules.

Operationally, this typically involves:

- detecting a target tag
- optionally requiring the value to contain a specific token or string

This makes it possible to:

- trigger only on relevant XML items
- filter multiple values coming from the same XML source
- isolate the right item for a macro, event, show load, or thumbnail

## Live DIGAS Enable / Disable

Autocaster supports live DIGAS enable/disable behavior.

This means operators can:

- temporarily disable DIGAS-driven reactions
- re-enable DIGAS without rebuilding the whole configuration

DIGAS live state can be controlled:

- from the Dashboard
- through the Trigger In API using `DIGAS_ENABLE`

## Typical Operational Workflow

A common DIGAS workflow looks like this:

1. configure XML source `A` and/or `B`
2. define the slot mappings
3. choose the XML source for the show
4. verify XML content changes are detected
5. confirm the expected actions or events happen
6. monitor the Dashboard for DIGAS state and related info

## Recommended Validation Checklist

When validating DIGAS integration, check:

- the XML source path is correct
- the XML source is accessible
- the selected show uses the correct source (`A` or `B`)
- the target tag is correct
- any optional value filter is correct
- the mapped slot type is the intended one
- expected live actions happen only when relevant changes occur
- dashboard DIGAS information is coherent

## Common DIGAS Use Cases

Typical DIGAS-driven workflows include:

- trigger `START` or `PAUSE` from external editorial state
- publish external events into special scenarios
- send a TriCaster macro based on XML content
- update a DataLink key for graphics or automation
- surface XML-derived info on the dashboard
- load a show based on XML metadata
- display a thumbnail related to the current content

## Common Problems

Frequent DIGAS issues include:

- wrong XML path
- XML content not changing as expected
- wrong tag selection
- wrong value filter
- DIGAS disabled live
- show configured to use the wrong XML source
- show load refused because runtime mode blocks it
- thumbnail retrieval path or URL mismatch

## Operational Recommendations

To keep DIGAS integration reliable:

- document which XML source each show uses
- document the meaning of each configured slot
- validate XML matching rules with real sample data
- test all critical actions before live use
- avoid relying on ambiguous XML values
- review dashboard diagnostics when DIGAS behavior looks wrong

## Related Pages

To continue, see:

- [Trigger In API](../../wiki/Trigger-In-API)
- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)
- [Troubleshooting](../../wiki/Troubleshooting)
