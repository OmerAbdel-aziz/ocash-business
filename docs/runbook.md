# Runbook

## Dev environment (Windows only)

| Tool | Expected | Current |
|---|---|---|
| Java | JDK 21 via `JAVA_HOME` | `D:\Java\jdk21.0.12_9` |
| Node | 24.x | 24.11.1 |
| Docker | running | 29.9.3 |
| Android SDK | platform-tools, platforms 36/37, build-tools | `C:\Users\user\AppData\Local\Android\Sdk` |
| `adb` | on PATH | 37.0.0 |
| Physical Android device | USB debugging enabled | **not connected yet** |
| iOS | deferred (ADR-0006) | no physical build |

`java` on PATH is still 17. The Maven wrapper and Gradle use `JAVA_HOME` (21), so this is
harmless. Do not change it unless a tool ignores `JAVA_HOME`.

The user environment now sets:

- `ANDROID_HOME` and `ANDROID_SDK_ROOT` to the SDK path.
- `platform-tools`, `emulator`, and `cmdline-tools\latest\bin` on the user `PATH`.

`cmdline-tools` 20.0 warns about SDK XML version 4. The installed packages work; update
Android Studio or the command-line tools if package installation fails.

## Android device setup

1. On the phone: **Settings → About phone → tap Build number 7 times**.
2. **Developer options → USB debugging** on.
3. Connect USB; choose **File transfer / MTP** if prompted.
4. Accept **Allow USB debugging** on the phone.
5. `adb devices -l` must list the device as `device`, not `unauthorized`.

If no physical device is available, install an emulator image. API 34 is the safest
Maestro-compatibility choice; confirm Maestro's current supported API levels first.

```bash
sdkmanager "system-images;android-34;google_apis;x86_64"
avdmanager create avd -n ocash-api34 -k "system-images;android-34;google_apis;x86_64" -d pixel_7
emulator -avd ocash-api34
```

## iOS

Deferred for V1 (ADR-0006). No physical iPhone build, no iOS signing, no live iOS demo.
A macOS CI job compiles the iOS project with code signing disabled. Any iOS visuals are
simulator or mockup material and must be labeled as such.

## Local stack

Added in Task 3: PostgreSQL 18.7, SonarQube Community Build 26.12, and the Sonar database.
SonarQube needs `vm.max_map_count=524288`; the compose/runbook records the WSL/Linux setup.

## Commands

Added as tasks land. Until then, see `spec/SPEC-platform.md` and `tasks/todo.md`.
