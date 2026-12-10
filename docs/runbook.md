# Runbook

## Dev environment (Windows only)

| Tool | Expected | Current |
|---|---|---|
| Java | JDK 21 via `JAVA_HOME` | `D:\Java\jdk21.0.12_9` |
| Node | 24.x | 24.11.1 |
| Docker | running | 29.9.3 |
| Android SDK | platform-tools, platforms 36/37, build-tools | `C:\Users\user\AppData\Local\Android\Sdk` |
| `adb` | on PATH | 37.0.0 |
| Physical Android device | Redmi 15, Android 16 (SDK 36), USB debugging | **connected and authorized** (`d8853c6e`) |
| Android emulator | API 34, Google APIs, x86_64 | fallback; image download incomplete (not needed while the Redmi 15 is available) |
| iOS | deferred (ADR-0006) | no physical build |

`java` on PATH is still 17. The Maven wrapper and Gradle use `JAVA_HOME` (21), so this is
harmless. Do not change it unless a tool ignores `JAVA_HOME`.

The user environment now sets:

- `ANDROID_HOME` and `ANDROID_SDK_ROOT` to the SDK path.
- `platform-tools`, `emulator`, and `cmdline-tools\latest\bin` on the user `PATH`.

`cmdline-tools` 20.0 warns about SDK XML version 4. The installed packages work; update
Android Studio or the command-line tools if package installation fails.

## Device signing spike — passed (2026-12-10)

- Device: Redmi 15 `25062RN2DY`, Android 16 / API 36, serial `d8853c6e`, verified boot green,
  TEE, no StrongBox.
- Key: EC P-256 in Android Keystore, per-use `AUTH_BIOMETRIC_STRONG`, invalidated by biometric
  enrollment.
- Result: `isInsideSecureHardware=true`, `securityLevel=TRUSTED_ENVIRONMENT`; server returned
  `{"verified":true,...}`.
- Evidence: `docs/evidence/device-signing-spike.png`; ADR-0004.
- Native harness (outside the repo): `D:\ocash-spike-native`; APK at
  `app\build\outputs\apk\debug\app-debug.apk`.
- Verifier: Spring Boot on `:8090`; run `adb reverse tcp:8090 tcp:8090` before the app.
- MIUI install: enable **Install via USB**, then
  `adb install --no-streaming -r app-debug.apk`. `adb shell input` is blocked by MIUI
  (`INJECT_EVENTS`), so the buttons must be tapped on the device.
- Expo module: `modules/device-signing` compiles/autolinks. The full Expo Android build on
  Windows is blocked by RN 0.88 new-arch codegen MAX_PATH in `react-native-gesture-handler`;
  build the app on macOS/Linux CI or EAS Build, or fix that codegen target.

## Android emulator (fallback)

The primary device is the Redmi 15. The emulator is a fallback only, and its keystore is
**software-backed**. Do not use it for the hardware-backed claim.

- Image: `system-images;android-34;google_apis;x86_64` (`x86_64-34_r14.zip`)
- AVD: `ocash-api34` (Pixel 7 profile)
- Boot: `emulator -avd ocash-api34 -gpu host -no-snapshot -no-boot-anim`
- Verify: `adb devices -l` → `emulator-5554  device`

`WHPX` is installed and usable on this machine. The SDK is at
`C:\Users\user\AppData\Local\Android\Sdk`.

`sdkmanager` failed while downloading the image with a TLS reset at 17%. The image can be
installed directly:

```powershell
curl.exe -L --retry 10 --retry-delay 5 --retry-all-errors -C - `
  -o D:\AndroidCache\x86_64-34_r14.zip `
  https://dl.google.com/android/repository/sys-img/google_apis/x86_64-34_r14.zip
```

Extract the zip into `system-images\android-34\google_apis\x86_64`, then create the AVD:

```powershell
echo no | avdmanager create avd -n ocash-api34 `
  -k "system-images;android-34;google_apis;x86_64" -d pixel_7 --force
```

The emulator keystore is **software-backed**. `KeyInfo.isInsideSecureHardware()` is false
on the emulator. Use the Redmi 15 for the hardware-backed claim; the emulator is only a
fallback for UI/dev work.

## iOS

Deferred for V1 (ADR-0006). No physical iPhone build, no iOS signing, no live iOS demo.
A macOS CI job compiles the iOS project with code signing disabled. Any iOS visuals are
simulator or mockup material and must be labeled as such.

## Local stack

Added in Task 3: PostgreSQL 18.7, SonarQube Community Build 26.12, and the Sonar database.
SonarQube needs `vm.max_map_count=524288`; the compose/runbook records the WSL/Linux setup.

## Commands

Added as tasks land. Until then, see `spec/SPEC-platform.md` and `tasks/todo.md`.
