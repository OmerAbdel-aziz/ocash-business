# ADR-0004: Device-bound signing with Android Keystore + BiometricPrompt

Status: Accepted — 2026-12-10
Related: PRD FR-2, FR-8, SC-P9

## Context

- The POC must prove a hardware-backed keypair gated by biometrics, with only the public
  key sent to the server, and an approval signed with the device key.
- `react-native-biometrics` 3.0.1 was evaluated and rejected: its Android implementation
  generates **RSA-2048** keys (`RSAKeyGenParameterSpec`, `SHA256withRSA`), not the ECDSA
  P-256 the design calls for, and it does not expose `KeyInfo`.
- The target device is a Redmi 15 (Android 16 / API 36). It has a TEE and no StrongBox.

## Decision

- Use a thin Expo module at `mobile/modules/device-signing/`:
  - EC P-256 in Android Keystore (`secp256r1`, `SHA256withECDSA`).
  - `setUserAuthenticationRequired(true)` with `AUTH_BIOMETRIC_STRONG` per use.
  - `setInvalidatedByBiometricEnrollment(true)`.
  - `BiometricPrompt` with a `CryptoObject(Signature)`; the private key never leaves the
    Keystore.
- The server issues a 32-byte random challenge with a 5-minute expiry; it is consumed on
  the first verification. The server verifies the ECDSA signature over the raw challenge
  bytes and rejects replays and wrong keys.
- Do not claim StrongBox. TEE (`TRUSTED_ENVIRONMENT`) is the hardware-backed level on this
  device.

## Evidence

- Device: Redmi 15 `25062RN2DY`, Android 16 / API 36, serial `d8853c6e`; verified boot
  green; file-based encryption; TEE; no StrongBox.
- Key info from the device:
  - `isInsideSecureHardware: true`
  - `securityLevel: TRUSTED_ENVIRONMENT`
- Server response:
  `{"verified":true,"isInsideSecureHardware":true,"securityLevel":"TRUSTED_ENVIRONMENT"}`
- Backend tests (4/4): valid signature accepted; replayed challenge rejected; signature
  from another key rejected; context loads.
- Screenshot: `docs/evidence/device-signing-spike.png`.

## Expo integration and Windows build note

- The local module compiles and autolinks in the Expo app (`device-signing:compileDebugKotlin`
  passed; Expo autolinking listed `device-signing (0.1.0)`).
- The full Expo Android build on Windows is blocked by React Native 0.88 new-architecture
  codegen object paths over 260 characters in `react-native-gesture-handler`
  (`RNGestureHandlerDetectorShadowNode.cpp.o`). This is a Windows toolchain/path limit,
  not a signing-module issue.
- The mechanism was proven with a minimal native Android harness outside the repo. The
  native harness is not part of the app architecture; only this ADR, the reusable Expo
  module, and the screenshot land in the repo.
- Mitigation for the app build: build on macOS/Linux CI or EAS Build, or remove/fix the
  gesture-handler new-architecture codegen target. This must be resolved before the Expo
  app itself can be demoed on Android.

## Consequences

- Hardware-backed TEE signing is proven on the physical Redmi 15.
- The identity module should adopt this module and add the biometric re-enrollment flow;
  enrolling a new biometric invalidates the existing key.
- The challenge store is in-memory for the spike. Identity and payroll need durable,
  one-time nonces with replay protection.
- The Expo app build blocker is recorded separately from the signing result; do not present
  the native harness as the final app.
