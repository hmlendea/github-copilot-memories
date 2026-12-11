---
name: mobile-application-design
description: "Use when designing React Native, Expo or Flutter application architecture, navigation, deep links, offline synchronisation, device permissions, notifications, biometrics, or store delivery."
---

# Mobile Application Design

## Define The Platform Contract

1. Identify the supported OS and device classes, existing stack, distribution channels, accessibility requirements, and differences between an emulator, development build and signed release. Select platform extensions only after confirming native build and revision compatibility.
2. Trace a journey from initial launch, resumed state and a deep link. Treat links and notification payloads as untrusted input; route only to declared destinations, parse parameters, and require the relevant authentication and resource authorisation prior to navigating. Verify the corresponding platform link association on representative devices.
3. Separate local interface state from durable data and the server authority. When an offline queue is necessary, record operation identity, ordering and repeatability. Specify conflict resolution, bounds, visible sync state, interrupted writes, and the fate of data on account switch.
4. Request device permissions in the relevant user action, using the least privilege required. Define the denied, restricted and revoked cases for camera, location, biometrics and notifications. Use platform key storage and device authentication to protect local access; a biometric prompt is not a substitute for server identity or authorisation.

## Verify On The Device

- For notifications, account for token refresh, account changes, duplicate or delayed delivery, foreground treatment and deep-link validation. Do not include restricted details in a payload visible on the lock screen.
- Measure application startup, frame time, memory and network consumption on representative hardware. Confirm background suspension and resumed execution; verify list virtualisation or native-thread animation only if it resolves an observed cost. Respect motion and accessibility settings.
- Use the native navigation idiom, predictable return navigation and documented unobstructed display areas; verify text scaling, touch controls, orientation and assistive technology. Use [UI Design Review](../ui-design-review/SKILL.md) for visual and interaction assessment.
- Verify the signed build, permission declarations, privacy disclosures, supported OS versions and upgrade from the previous release prior to store submission. Determine what a staged rollout can pause versus reverse, and whether an over-the-air revision is compatible with the installed native binary. Submission and promotion require authority.

Report the device and build matrix, observed journey and failure results, data and permission decisions, and any simulator-only or store-verification gaps.
