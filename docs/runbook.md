# Runbook

## Dev environment (Windows only)

| Tool | Expected | Current |
|---|---|---|
| Java | JDK 21 via `JAVA_HOME` | `D:\Java\jdk21.0.12_9` |
| Node | 24.x | 24.11.1 |
| Docker | running | 29.9.3, disk image on `D:\Docker\wsl` (10.3 GB) |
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

## Local stack (Docker Compose + local SonarQube)

| Service | Container | Host endpoint | Image |
|---|---|---|---|
| App database | `ocash-db` | `127.0.0.1:5434` | `postgres:18.7` |
| Sonar database | `ocash-sonar-db` | `127.0.0.1:5435` | `postgres:17` |
| SonarQube (host process) | — | http://localhost:9000 | official 26.12.0.136340 distribution |

Ports 5432 and 5433 are already used on this machine (the WSL PostgreSQL and the Strapi
project's Postgres), so `infra/.env` overrides the host ports to 5434/5435. Container ports
stay 5432, and Compose reads `infra/.env` automatically. All host ports bind to `127.0.0.1`.

### Databases

```bash
docker compose -f infra/compose.yml up -d       # app DB + Sonar DB
docker compose -f infra/compose.yml ps
docker compose -f infra/compose.yml down        # stop, keep data
docker compose -f infra/compose.yml down -v     # stop and delete all volumes
```

Verify the app database:

```powershell
docker exec ocash-db psql -U ocash -d ocash -c "select 1;"
```

### SonarQube (local host process)

Docker Hub's CDN is blocked from this country for the SonarQube image; the public mirrors do
not carry it, and MCR/Adoptium downloads stall. The official distribution host is reachable,
so local development runs SonarQube directly on Windows (ADR-0003):

- Distribution: `D:\ocash-sonar\sonarqube-26.12.0.136340`, SHA-256
  `A434EFB0BE39926F8A50D0C06180E9746EB532F48A3E1077434ED0564B8A92CE` (matches the published
  `.sha256`).
- JRE: the distribution's bundled JRE 21, or JDK 21 via `SONAR_JAVA_PATH`. `java` on PATH is
  17 and is too old for SonarQube 26.12.
- Database: `jdbc:postgresql://localhost:5435/sonar`, configured in `conf/sonar.properties`.

Start it:

```powershell
$env:SONAR_JAVA_PATH = 'D:\Java\jdk21.0.12_9\bin\java.exe'
Start-Process cmd -ArgumentList '/c',
  '"D:\ocash-sonar\sonarqube-26.12.0.136340\bin\windows-x86-64\StartSonar.bat"' `
  -WorkingDirectory 'D:\ocash-sonar\sonarqube-26.12.0.136340\bin\windows-x86-64' -WindowStyle Hidden
```

`http://localhost:9000/api/system/status` returns `UP` after 1-3 minutes on first boot. Logs
are in `D:\ocash-sonar\sonarqube-26.12.0.136340\logs`.

Stop every SonarQube JVM before resetting its database:

```powershell
Get-CimInstance Win32_Process -Filter "Name='java.exe'" |
  Where-Object { $_.CommandLine -match 'ocash-sonar' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

The compose `sonarqube` service stays behind the `sonar` profile for machines and CI where
the image is reachable:

```bash
docker compose -f infra/compose.yml --profile sonar up -d
```

CI uses the official `sonarqube:26.12.0.136340-community` image; GitHub runners can pull it.

### Reset order

1. Stop SonarQube (command above).
2. `docker compose -f infra/compose.yml down -v`.
3. `docker compose -f infra/compose.yml up -d`.
4. Start SonarQube again; it recreates its schema on first boot.

### Docker Desktop storage

Docker Desktop keeps every image and volume in one WSL disk image. On this machine it lives
on **D:** because the system drive is small:

- Disk image: `D:\Docker\wsl\DockerDesktopWSL\disk\docker_data.vhdx` (10.3 GB)
- System distro: `D:\Docker\wsl\DockerDesktopWSL\main\ext4.vhdx`
- Set in Docker Desktop: **Settings → Resources → Advanced → Disk image location**.

If Docker Desktop fails to start after moving the disk image with
`WSL/Service/RegisterDistro/MountDisk/HCS/E_ACCESSDENIED`, the VHDX is owned by the wrong
account. WSL only attaches a VHDX that the invoking user owns. Fix:

```powershell
icacls "D:\Docker\wsl\DockerDesktopWSL" /setowner "$env:USERNAME" /T /C
icacls "D:\Docker\wsl\DockerDesktopWSL" /grant "${env:USERNAME}:(OI)(CI)F" /T /C
wsl --shutdown
```

Then quit Docker Desktop completely and start it again. The same check applies to any
`--import-in-place` distro: `(Get-Acl <disk>.vhdx).Owner` must be your user.

### `vm.max_map_count` (WSL2 / Docker Desktop)

SonarQube's Elasticsearch needs `vm.max_map_count >= 524288`. Docker Desktop runs the
engine on the WSL2 kernel, so check the value there:

```powershell
wsl -d Ubuntu -- sysctl vm.max_map_count fs.file-max
```

This machine reports `vm.max_map_count = 1048576`, above the requirement, so no change is
needed. If SonarQube fails to start with
`max virtual memory areas vm.max_map_count [65530] is too low`, raise it in the running VM
and restart the stack:

```bash
docker run --rm --privileged alpine sysctl -w vm.max_map_count=524288
```

That survives until Docker Desktop restarts. On native Linux and CI, persist it with
`sudo sysctl -w vm.max_map_count=524288` (or `/etc/sysctl.d/99-sonarqube.conf`) before
starting the stack.

## Commands

Added as tasks land. Until then, see `spec/SPEC-platform.md` and `tasks/todo.md`.
