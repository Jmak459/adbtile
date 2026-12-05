# Android Toolkit — Initial Engineering Roadmap

## Repository baseline

This project currently contains an Android Quick Settings tile for enabling and disabling USB debugging. It is a fork of the Apache-2.0-licensed ADB Tile project. The existing application requests the privileged `WRITE_SECURE_SETTINGS` permission and exposes a Quick Settings tile; it does not currently provide a general-purpose device-management suite.

This roadmap is a planning document only. It does not claim that any planned capability has been implemented.

## Product objective

Evolve this codebase into a practical Android device-management toolkit, with a user-controlled interface and explicit permission boundaries. The initial target device is a Samsung Galaxy S26 Ultra running Android 17 / One UI 9, as reported by the project owner. Runtime compatibility must be verified on-device before release.

## Design constraints

- Do not require root for baseline features.
- Use documented Android APIs wherever possible.
- Treat ADB, Wireless debugging, Shizuku, and root as distinct execution/privilege paths; never imply that one grants the permissions of another.
- Explain the permission and security impact before enabling privileged operations.
- Require explicit confirmation for destructive or security-sensitive actions.
- Do not collect credentials, tokens, private keys, or personal device data unnecessarily.
- Never silently disable security controls, bypass application protections, or execute arbitrary commands from untrusted input.
- Keep the existing ADB Quick Settings tile functional while new features are developed.

## Proposed feature phases

### Phase 0 — Baseline and build verification

- Record the current application architecture, SDK levels, dependencies, manifest declarations, and signing/build requirements.
- Verify the upstream fork history and preserve attribution and license notices.
- Establish a reproducible debug build and basic regression checks.
- Confirm Android 17 / One UI 9 compatibility on the target device.

### Phase 1 — Device information dashboard

- Display Android version, SDK level, manufacturer/model, build fingerprint (with privacy-conscious presentation), ABI, and available storage.
- Show ADB / Wireless debugging state only through supported APIs or a clearly identified connected ADB session.
- Distinguish unavailable information from a confirmed disabled state.

### Phase 2 — Permission and connection manager

- Explain and detect supported Shizuku availability and authorization state.
- Provide guided setup for Android Wireless debugging and pairing, without storing pairing codes or debugging credentials.
- Display the active execution backend and its effective privilege level before running an operation.
- Provide a clear disconnect/revoke path.

### Phase 3 — Safe ADB utility library

- Add curated, documented commands for read-only diagnostics first.
- Validate command arguments and use fixed command templates; do not concatenate arbitrary untrusted shell input.
- Add explicit previews and confirmations for changes.
- Log operation names and outcomes locally without storing sensitive command output by default.

### Phase 4 — Application manager

- List installed packages using permitted APIs or an authorized ADB/Shizuku backend.
- Show package name, install source when available, version, and user/system classification where available.
- Offer only operations supported by the active privilege level.
- Explain that disabling or uninstalling system packages can break device functions; require package-specific confirmation and provide recovery guidance where feasible.

### Phase 5 — Testing, security, and release

- Add unit tests for command construction, permission-state handling, and safety checks.
- Add instrumentation tests for supported Android versions.
- Review exported components, permissions, storage access, backup behavior, and dependency vulnerabilities.
- Document limitations by Android version and device manufacturer.
- Produce signed release artifacts only after the owner supplies and securely manages signing credentials.

## Immediate next engineering tasks

1. Inspect the complete ADB Tile source, Gradle catalog, and upstream changes.
2. Establish the current minimum/target SDK and supported Android API range.
3. Add a baseline build workflow and tests before changing runtime behavior.
4. Decide whether to retain this lightweight app as the ADB-control module or create a separate application for the broader toolkit.

## Current implementation status

Only the original ADB Tile functionality has been inspected. The phases above are proposals, not implemented features. No device has been connected or tested by this repository workflow.
