# Concepts

This page defines the main operational concepts used by **Autocaster**.

It is intended to provide a shared vocabulary for users, operators, and support discussions.

## Microphones

Autocaster can manage up to **8 microphones**.

Each microphone can be associated with:

- a camera
- a close-up preset or macro
- a shot type
- an editorial weight
- timing rules such as focus, unfocus, jitter, and presence/listening behavior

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

Autocaster supports three main shot types:

- `PTZ`
- `FIXE`
- `SEMI-FIXE`

### `PTZ`

Used when the camera needs time to move before the shot is safely taken.

### `FIXE`

Used when the camera is already stable and can be taken immediately or with minimal delay.

### `SEMI-FIXE`

Used for workflows where the shot can behave like PTZ on first use, then more like a fixed shot on subsequent reuse under the right conditions.

These shot types influence timing and on-air behavior.

## Focus, Unfocus, And Jitter

Autocaster does not simply switch shots on every microphone change.  
It uses timing rules to keep output usable and editorially stable.

### Focus

Focus time helps protect the current shot for a minimum duration.

### Unfocus

Unfocus behavior helps control how and when the system becomes ready to leave the current shot.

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

## Beauty Shots

Beauty shots are fallback or breathing shots used when they make editorial sense.

They are typically used:

- when no speaker should dominate visually
- during silence or lower activity phases
- as a visual reset or pacing tool

Autocaster can also use **conditional beauty** behavior depending on show configuration and live conditions.

## Special Scenarios

Autocaster supports **4 special slots**.

These are intended for event-driven editorial moments that should temporarily override normal automatic selection.

A special scenario usually has:

- an entry trigger
- an exit trigger
- a target shot or preset behavior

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
