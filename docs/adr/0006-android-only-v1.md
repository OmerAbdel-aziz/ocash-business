# ADR-0006: Android-only physical demo for V1

Status: Accepted — 2026-12-09
Supersedes: PRD §3 "Platforms: Android and iOS, both demoed on physical devices" for V1.

> Update 2026-12-09: ADR-0007 replaces the physical Android device with the API 34 emulator.
> The iOS deferral in this ADR stands.

## Context

- The Week 0 plan asks for a biometric-gated P-256 key on a physical Android device and a
  physical iPhone.
- No paid Apple Developer account is active.
- Expo documents that **EAS iPhone device builds require a paid Apple Developer account**.
  The only way to install a development build on an iPhone without a paid account is a
  **local build on macOS** with a free Apple ID + Xcode Personal Team.
- The team's environment is Windows-only. There is no Mac available for the iOS build.
- The app is React Native/Expo and is intended to stay cross-platform.

Source: https://docs.expo.dev/develop/development-builds/introduction/

## Decision

V1 demos on a **physical Android device only**. iOS is deferred:

- No iOS physical-device build, signing, or live demo in V1.
- Keep the JS/TS code cross-platform and add an **iOS compile check** on a macOS GitHub
  Actions runner with code signing disabled, so native-project breakage is caught.
- If iOS visuals are needed, use a simulator build or static mockups, clearly labeled as
  **not a physical-device demo**. Do not present a fake live iOS signing flow.
- iOS signing, device enrollment, and physical-device support move to V1.1, or to a later
  environment with a Mac or a paid Apple Developer account.

## Consequences

- The PRD's "both platforms on physical devices" success criterion is not met for V1. The
  demo script and README must say Android-only.
- The hiring/bank audience sees a smaller platform surface. Mitigate with cross-platform
  code, the iOS compile check, and a clear roadmap item.
- No Apple Developer cost in V1.
- ADR-0004 (signing spike) is Android-only. The spec, plan, tasks, constraints, and README
  are updated to match.
