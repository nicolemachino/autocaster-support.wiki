# Concepts

This page defines the main operational concepts used by **Autocaster**.

It is intended to provide a shared vocabulary for users, operators, and support discussions.

## Microphones

Autocaster can manage up to **8 microphones**.

Each microphone can be associated with:

- one or two plan slots, `A` and `B`
- a camera per plan
- a close-up preset or move/take macro per plan
- a shot type per plan
- an editorial weight
- timing rules such as focus, jitter, and presence/listening behavior

In practice, microphones are central to Autocaster’s decision-making.  
Shot selection is strongly influenced by microphone activity and timing state.

## Cameras

Autocaster works with **2 to 16 cameras**, depending on TriCaster configuration.

Each microphone, group, beauty shot, or special scenario can reference one of these cameras.

## Presets And Macros

Autocaster relies on TriCaster presets and macros to move to or take a shot.

Depending on the show setup, a shot may use:

- a preset
- a move macro
- a take macro
- a simpler direct macro-based approach

Autocaster can also validate whether expected macros are available from TriCaster.

## Shot Types

Autocaster supports the following shot types:

- `PTZ`
- `PTZ long`
- `FIXE`
- `MACRO_FIXE`
- `SEMI-FIXE`

### `PTZ`

Used when the camera needs time to move before the shot is safely taken.

The switch delay comes from the configured `planTimings.PTZ` value.

### `PTZ long`

Used like `PTZ`, but with a separate longer timing bucket.

This is useful when a specific class of moves needs more time before the on-air macro is sent.

The switch delay comes from the configured `planTimings["PTZ long"]` value.

### `FIXE`

Used when the camera is already stable and can be taken immediately or with minimal delay.

The switch delay comes from the configured `planTimings.FIXE` value.

### `MACRO_FIXE`

Used for macro-driven fixed behavior.

Operationally, it is treated as fixed-like timing, so it uses the `FIXE` delay and participates in the same fixed-camera conflict checks as `FIXE`.

### `SEMI-FIXE`

Used for workflows where the shot can behave like PTZ on first use, then more like a fixed shot on subsequent reuse under the right conditions.

The first recall on a camera uses PTZ-like timing. Reusing the same camera after it has been primed can use fixed-like timing. A later PTZ move on that camera can reset this priming, so the next semi-fixed recall again needs PTZ-like timing.

These shot types influence timing, on-air safety, and whether Autocaster is allowed to move or take a camera immediately.

## Mic Plan Slots

Each microphone can expose plan slot `A` and plan slot `B`.

This allows one microphone to have more than one configured shot strategy, for example:

- a primary close-up
- an alternate close-up
- different weights, focus, or jitter values
- different presets or macros

Older shows may still contain legacy single-plan microphone fields. Current behavior migrates those fields into the plan-slot model where appropriate.

## Focus, Presence Timing, And Jitter

Autocaster does not simply switch shots on every microphone change.  
It uses timing rules to keep output usable and editorially stable.

### Focus

Focus time helps protect the current shot for a minimum duration.

### Listen Timeout

Listen timeout controls when a microphone that was speaking moves into listening-style behavior after it stops being heard.

### Presence Timeout

Presence timeout controls when a microphone becomes absent after longer silence.

### Jitter

Jitter adds controlled timing variation to avoid mechanical or overly predictable switching patterns.

## Editorial Weight

Each shot candidate can carry an editorial weight.

This helps Autocaster prefer some speakers or shot types over others when multiple valid options are available.

Weight is only one part of the decision.  
Timing state, shot type, recent history, and scenario rules also matter.

## Presence States

Autocaster uses microphone presence-style states to determine which shots are eligible.

Typical operational states include:

- `present`
- `listening`
- `absent`

These states influence whether a microphone can justify:

- a main on-air shot
- a listening shot
- no shot at all

## Group Shots

Autocaster supports logical group shots such as:

- `MIC1 + MIC2`
- `MIC1 + MIC2 + MIC3`

These are used when several microphones share a meaningful combined framing strategy.

Group shots can be editorially useful when:

- several people are active
- a shared camera view exists
- a combined shot is preferable to repeated close-up switching

## Beauty And Conditional Beauty Shots

Beauty shots are fallback or breathing shots used when they make editorial sense.

They are typically used:

- when no speaker should dominate visually
- during silence or lower activity phases
- as a visual reset or pacing tool

Autocaster currently supports up to **4 beauty slots**:

- `A`
- `B`
- `C`
- `D`

Autocaster can also use up to **4 conditional beauty slots**.

Conditional beauty shots are tied to configured microphone combinations. They can be inserted when their exact active-microphone condition remains stable long enough, using their own insert timing settings when configured.

Beauty and conditional beauty hold duration is controlled by the shared beauty hold timing settings.

## Special Scenarios

Autocaster supports **4 special slots**.

These are intended for event-driven editorial moments that should temporarily override normal automatic selection.

A special scenario usually has:

- an entry trigger
- an exit trigger
- a target shot or preset behavior
- a shot type

This is useful for controlled transitions, custom production moments, or external workflow integration.

## Events

Autocaster uses internal and external events to drive some advanced behaviors.

Examples include:

- external event triggers
- engine-state events
- special scenario entry/exit events

These events are especially important for:

- Trigger In workflows
- DIGAS integration
- special scenarios

## Dynamism

Autocaster includes a live **dynamism** setting.

Dynamism affects the editorial rhythm of the automatic selection logic.  
Depending on configuration, it can influence timing, pacing, and beauty-related behavior.

This makes it possible to adapt the directing style to the type of program or live situation.

## Timing Families

Several timing families affect shot selection:

- `focusMs`: protects a selected shot for a minimum duration
- `jitterMs`: adds controlled variation to avoid mechanical switching
- `listenTimeoutMs`: moves a microphone from speaking/present behavior toward listening behavior
- `presenceTimeoutMs`: moves a microphone toward absent behavior after longer silence
- `beautyInsert*`: controls when beauty shots may be inserted
- `conditionalBeautyInsert*`: controls when conditional beauty shots may be inserted
- `beautyHold*`: controls target beauty and conditional beauty hold duration
- `planTimings.PTZ`, `planTimings["PTZ long"]`, and `planTimings.FIXE`: control switch delay by shot type

## DIGAS Integration

Autocaster can monitor DIGAS-compatible XML sources and react to detected values or tags.

Depending on configuration, DIGAS can trigger:

- Autocam actions
- events
- TriCaster macros
- DataLink updates
- dashboard information
- show loading
- thumbnail retrieval

## Trigger In

Autocaster exposes a simple HTTP-based Trigger In mechanism so external systems can:

- start or stop Autocam
- pause or resume it
- freeze the current state
- change dynamism
- enable or disable DIGAS
- load a show
- publish external events

## Dashboard Lite

In addition to the main UI, Autocaster provides a simplified page at:

- `/dashboard`

This view is intended for fullscreen operational display, such as:

- control rooms
- multiview environments
- confidence monitoring

## Logs And Diagnostics

Autocaster includes runtime logs and operational diagnostics to help identify issues such as:

- TriCaster communication failures
- missing macros
- DIGAS errors
- dashboard capture problems
- support-relevant runtime anomalies

## Why These Concepts Matter

Most support and configuration questions become easier when the following are clearly identified:

- which microphones are involved
- which cameras and presets are mapped
- which shot types are used
- which timings are active
- whether a group, beauty, or special scenario is involved
- whether DIGAS or Trigger In is part of the workflow

If you are unsure how a feature behaves in practice, continue with:

- [Web Interface](../../wiki/Web-Interface)
- [Trigger In API](../../wiki/Trigger-In-API)
- [DIGAS Integration](../../wiki/DIGAS-Integration)
- [Troubleshooting](../../wiki/Troubleshooting)
