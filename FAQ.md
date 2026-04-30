# FAQ

This page answers common public questions about **Autocaster**.

## Does This Repository Contain The Source Code?

No.

This repository is public and is intended only for:

- support
- issue tracking
- public documentation

The Autocaster implementation is private and proprietary.

## What Is Autocaster?

Autocaster is a live production assistant for **NewTek TriCaster** environments.

It monitors microphone activity, applies editorial logic, and automatically selects the most relevant shot in real time.

## How Many Microphones And Cameras Are Supported?

Autocaster supports:

- up to **8 microphones**
- **2 to 16 cameras**, depending on TriCaster configuration

## What Shot Types Are Supported?

Autocaster supports:

- `PTZ`
- `PTZ long`
- `FIXE`
- `MACRO_FIXE`
- `SEMI-FIXE`

These shot types affect timing and switching behavior.

## Does Autocaster Support Group Shots?

Yes.

Autocaster supports logical group shots such as:

- `MIC1 + MIC2`
- `MIC1 + MIC2 + MIC3`

depending on show configuration and camera logic.

## Does Autocaster Support Beauty Shots?

Yes.

Autocaster supports beauty-style fallback or breathing shots, including up to 4 beauty slots and up to 4 conditional beauty slots in current versions.

## What Are Special Scenarios?

Autocaster supports up to **4 special scenario slots**.

These are event-driven editorial overrides that temporarily take precedence over normal automatic shot selection.

## Can External Systems Control Autocaster?

Yes.

Autocaster provides a **Trigger In API** that allows external systems to send HTTP commands such as:

- `START`
- `STOP`
- `PAUSE`
- `RESUME`
- `FREEZE`
- `DYNAMISM`
- `DIGAS_ENABLE`
- `SHOW_LOAD`

See:

- [Trigger In API](../../wiki/Trigger-In-API)

## Can DIGAS Be Integrated?

Yes.

Autocaster supports DIGAS / XML-driven workflows including:

- actions
- events
- macros
- DataLink updates
- dashboard information
- show loading
- thumbnail-related behavior

See:

- [DIGAS Integration](../../wiki/DIGAS-Integration)

## Can DIGAS Be Disabled Live?

Yes.

DIGAS can be enabled or disabled live:

- from the Dashboard
- through Trigger In using `DIGAS_ENABLE`

## What Is The `/dashboard` Page?

`/dashboard` is a simplified fullscreen operational view.

It is intended for:

- control rooms
- multiview displays
- confidence monitoring

It focuses on status visibility rather than editing.

## Can Autocaster Show A Dashboard In TriCaster?

Yes.

Autocaster can generate a dashboard image for a TriCaster buffer workflow, depending on configuration.

See:

- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)

## Why Does `SHOW_LOAD` Fail Sometimes?

`SHOW_LOAD` is blocked while Autocam is `ON`.

It is only allowed when Autocam is:

- `OFF`
- `PAUSE`
- `FREEZE`
- `SPECIAL`

This is a runtime safety rule.

## Where Can I See Errors?

Operational issues can usually be identified through:

- the main Dashboard
- recent diagnostics
- the Logs area

See:

- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)
- [Troubleshooting](../../wiki/Troubleshooting)

## Where Can I Find Logs?

Logs are available through the application’s log features, depending on permissions and deployment.

They can be used to investigate:

- TriCaster issues
- DIGAS issues
- dashboard capture issues
- Trigger In activity
- runtime errors

## What Should I Include In A Support Request?

When possible, include:

- version
- active show ID
- current Autocam mode
- screenshots
- recent diagnostics
- logs
- whether the issue involves DIGAS, Trigger In, or dashboard buffer

## Can I Ask For Features In This Repository?

Yes.

This public repository is intended for:

- bug reports
- feature requests
- support questions

## Can I Post Customer Data Or Credentials?

No.

Because the support repository is public, do not post:

- credentials
- sensitive IP addresses
- confidential customer information
- internal proprietary files

## Where Should I Start If I Am New?

Start with:

- [Getting Started](../../wiki/Getting-Started)
- [Concepts](../../wiki/Concepts)
- [Web Interface](../../wiki/Web-Interface)
