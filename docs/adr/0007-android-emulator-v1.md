# ADR-0007: Android emulator for V1 development and demo

Status: Accepted — 2026-12-09
Related: ADR-0006 (Android-only V1)

> Update 2026-12-09: a physical **Redmi 15** (Android 16 / API 36, serial `d8853c6e`) is
> connected and authorized for USB debugging. Use it for the signing spike and, if the
> TEE-backed key is confirmed, the demo. The emulator remains a fallback. The
> hardware-backed caveat is now testable on the device.

## Context

- The personal Android phone carries real payment apps. Enabling USB debugging and
  installing a development build on it is not acceptable.
- A physical Android device with USB debugging is therefore unavailable.
- Android Emulator (API 34, Google APIs, x86_64) is available on Windows with WHPX.
- The PRD requires a hardware-backed keypair gated by biometric (Android Keystore). The
  emulator's keystore is software-backed; `KeyInfo.isInsideSecureHardware()` is expected
  to return `false`. The signing flow can be exercised, but hardware backing cannot be
  proven on the emulator.

## Decision

- Use an **Android emulator (API 34, Google APIs, x86_64)** for V1 development, the signing
  spike, and the demo.
- The demo and README must label the keystore as **emulator/software-backed**. Do not claim
  hardware-backed key storage.
- Keep hardware-backed validation as an open Week 0 item: run the same spike on a clean,
  dedicated physical Android device or a cloud physical device before making the
  bank-facing hardware-backed claim.
- If no clean device is available by the demo, the PRD's FR-2 hardware-backed requirement is
  partially met: the flow is proven, hardware backing is unverified.

## Consequences

- Fast, reproducible environment; no risk to the user's personal phone.
- The bank-facing security claim is weaker until validated on a real device.
- The emulator supports biometric simulation and Keystore APIs; the flow, tamper rejection,
  and server verification still work.
- iOS remains deferred (ADR-0006).
