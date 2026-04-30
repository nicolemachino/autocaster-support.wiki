# Getting Started

This page provides a public operational overview for first-time setup and validation of **Autocaster**.

It is intended for operators, support users, and administrators working with a deployed Autocaster instance.

## Before You Start

Make sure you have:

- access to a running Autocaster instance
- access to the Autocaster web UI
- access to the target **NewTek TriCaster** on the network
- the information needed to configure TriCaster connectivity
- the required show data or enough information to create a first show

If you plan to use external automation or newsroom workflows, you may also need:

- Trigger In configuration details
- DIGAS / XML source information

## First Login

Open the Autocaster web UI in your browser.

Depending on your deployment, you will be given credentials for one of the supported roles:

- `admin`
- `operator`

If login fails:

- verify the correct username and password
- confirm that the Autocaster service is running
- check whether the instance is reachable over the network

## Initial TriCaster Validation

Before loading a show, verify that TriCaster communication is working correctly.

In the UI, go to the settings area related to TriCaster and confirm:

- TriCaster host or IP is correct
- HTTP communication is working
- audio WebSocket is connected
- tally WebSocket is connected

If macros are used in your workflow, refresh the macro list and confirm that:

- the refresh succeeds
- expected presets and macros are visible
- required macros are not missing

## Create Or Load A Show

Autocaster works with shows that define the editorial and technical mapping of your production.

Depending on your setup, you can:

- load an existing show
- create a new show
- duplicate an existing show and adapt it

A show typically contains:

- microphone assignments
- microphone plan slots `A` and `B`
- camera assignments
- presets or macros
- shot types
- timing and weighting rules
- group shots
- beauty shots
- conditional beauty shots
- special scenarios

## Configure The Main Show Elements

At minimum, review the following:

### Microphones

For each microphone, verify:

- plan `A` and plan `B` if both are used
- target camera for each active plan
- close-up preset or move/take macro
- shot type, including `PTZ`, `PTZ long`, `FIXE`, `MACRO_FIXE`, or `SEMI-FIXE`
- editorial weight
- timing behavior

### Cameras And Presets

Verify that all required cameras and related presets/macros are available from TriCaster.

### Beauty Shots

Configure at least one valid beauty shot if your workflow relies on fallback or breathing shots.

Current shows can use up to 4 beauty slots and up to 4 conditional beauty slots. Conditional beauty is useful when a specific combination of active microphones should produce a dedicated breathing or wide shot.

### Special Scenarios

If your production uses external events or custom editorial transitions, review the 4 special slots and their trigger logic.

## Check Dashboard Status

Once the show is loaded, open the main dashboard and verify:

- the correct show is active
- TriCaster status is healthy
- the Autocam mode is as expected
- microphones react correctly
- current and next shot information is visible
- DIGAS status is correct if DIGAS is used

Autocaster also provides a simplified fullscreen operational page at:

- `/dashboard`

This view is useful for control rooms, confidence monitoring, or multiview setups.

## Test Live Operation

Before using Autocaster in production, validate these behaviors:

- microphone activity is detected correctly
- the expected shots are selected
- PTZ / PTZ long / fixed / macro-fixed / semi-fixed timings behave as expected
- group shots behave correctly
- beauty behavior is acceptable
- conditional beauty behavior is acceptable if configured
- special scenarios react correctly if configured
- Trigger In commands work if used
- DIGAS actions work if used

## Recommended First Validation Checklist

Use this checklist after initial setup:

- Autocaster web UI opens correctly
- login works
- TriCaster host/IP is correct
- TriCaster HTTP communication works
- audio WebSocket is connected
- tally WebSocket is connected
- macro list refresh works
- no required macro is missing
- the correct show is loaded
- microphone states react correctly
- current and next shot are visible
- dashboard errors are clear or absent
- DIGAS status is correct if used
- `/dashboard` loads correctly

## Common First-Time Problems

Typical startup issues include:

- TriCaster not reachable over the network
- wrong TriCaster host or port
- missing TriCaster macros
- show references cameras or macros that are not available
- DIGAS XML source not accessible
- dashboard buffer capture not working because browser dependencies are missing

If something is not working as expected, continue with:

- [Troubleshooting](../../wiki/Troubleshooting)

## Next Pages

After this page, the most useful references are:

- [Concepts](../../wiki/Concepts)
- [Web Interface](../../wiki/Web-Interface)
- [Trigger In API](../../wiki/Trigger-In-API)
- [DIGAS Integration](../../wiki/DIGAS-Integration)
