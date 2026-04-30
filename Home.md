# Autocaster Wiki

Welcome to the public documentation space for **Autocaster**.

Autocaster is a live production assistant for **NewTek TriCaster** environments. It monitors microphone activity, applies editorial rules, and automatically selects the most relevant shot in real time.

This wiki is intended for:

- operators
- technical support users
- integrators
- administrators

This wiki does **not** include source code or proprietary implementation details.

## What Autocaster Does

Autocaster helps automate live directing workflows by combining:

- microphone activity monitoring
- camera and preset assignment
- editorial weights and timings
- PTZ / PTZ long / fixed / macro-fixed / semi-fixed shot rules
- group shots
- beauty and conditional beauty shots
- special event-driven scenarios
- TriCaster integration
- DIGAS / XML integration
- external Trigger In commands

## Main Areas

![Autocaster main dashboard](images/dashboard-main.png)

### Product Basics

- [Getting Started](../../wiki/Getting-Started)
- [Concepts](../../wiki/Concepts)

### Operations

- [Web Interface](../../wiki/Web-Interface)
- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)

### Integrations

- [Trigger In API](../../wiki/Trigger-In-API)
- [DIGAS Integration](../../wiki/DIGAS-Integration)

### Deployment And Support

- [Deployment and Updates](../../wiki/Deployment-and-Updates)
- [Troubleshooting](../../wiki/Troubleshooting)
- [FAQ](../../wiki/FAQ)
- [Changelog](../../wiki/Changelog)

## High-Level Feature Summary

Autocaster currently supports:

- up to **8 microphones**
- **2 to 16 cameras**, depending on TriCaster configuration
- shot types: `PTZ`, `PTZ long`, `FIXE`, `MACRO_FIXE`, `SEMI-FIXE`
- close-up, group, beauty, conditional beauty, and special shots
- two mic plan slots per microphone: `A` and `B`
- up to **4 beauty slots** and **4 conditional beauty slots**
- up to **4 special scenario slots**
- live **dynamism** control
- configurable `PTZ`, `PTZ long`, and `FIXE` timing delays
- DIGAS-triggered actions and events
- external HTTP triggers such as `START`, `STOP`, `PAUSE`, `RESUME`, `FREEZE`, `DYNAMISM`, `DIGAS_ENABLE`, and `SHOW_LOAD`
- a main web dashboard plus a fullscreen `/dashboard` view
- runtime logs and support diagnostics

## Interface Preview

The current support documentation includes screenshots for the main operator dashboard, the fullscreen Dashboard Lite view, show configuration, TriCaster / Trigger In settings, logs and diagnostics, and service administration.

- [Web Interface](../../wiki/Web-Interface)
- [Dashboard and Diagnostics](../../wiki/Dashboard-and-Diagnostics)

## Typical Use Cases

Autocaster is typically used to:

- automate shot selection during multi-speaker productions
- manage PTZ-based directing with editorial timing constraints
- trigger behavior from external systems
- integrate XML-driven workflows through DIGAS
- expose a simplified operational dashboard to control rooms or multiviewers

## Before Opening A Support Issue

Please:

- read the relevant documentation page first
- search existing issues
- avoid posting sensitive information in public

Do not include:

- credentials
- confidential customer information
- private network details
- proprietary internal files

## Support Repository

The public support repository is available here:

- [Autocaster Public Support](https://github.com/nicolemachino/autocaster-support)
