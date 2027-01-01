# TempOrigin

**TempOrigin** is a lightweight Android utility built for Vivo and iQOO devices running **OriginOS**. It supports OriginOS 6 and Android 13, 14, and 15+.

The app uses Google's Dynamic System Update (DSU) mechanism to start a second isolated system on the device with one tap. It uses the current read-only system partition and allocates protected virtual storage from 2 to 64 GB.

---

## Features

- **Fast DSU launch:** No large GSI images are required. The app mounts the existing `/system` partition as read-only and creates a clean virtual `/data` partition.
- **Shizuku integration:** DSU can be started through a privileged shell without a PC or permanent root access.
- **Separate settings screen:** `SettingsActivity` provides theme, language, and Shizuku permission controls.
- **Material You design:** The interface follows Material 3 and adapts to the device wallpaper colors.
- **Micro-animations:** The app uses smooth color transitions and 1.05x scale-pop effects for settings selections.
- **Live localization:** The interface can switch between Russian and English without restarting the app.
- **SELinux restriction support on Android 13+:** The `isDsuInstalledRobust` function checks `gsi_tool status` through the Shizuku context for reliable DSU status detection.
- **ADB tools:** Without Shizuku, the app generates and copies ready-to-use commands for starting and removing DSU.

---

## Project architecture

The application uses **Kotlin** and **Jetpack Compose**:

```text
[MainActivity]
  ├── InfoCard
  ├── SettingsCard
  ├── InstalledDsuBox
  └── TopBar
          │
          ▼
[SettingsActivity]
  ├── ShizukuPermissionCard
  └── SettingsAndAboutCard
```

---

## Building the APK

The repository includes `build_apk.sh`, which installs Gradle and the required Android SDK components before compiling the app.

### Automatic build

Run the script from a Linux terminal:

```bash
chmod +x build_apk.sh
./build_apk.sh
```

The release APK is written to:

```text
app/build/outputs/apk/release/app-release.apk
```

### Manual build

1. Install JDK 17 or newer.
2. Build a debug APK:

   ```bash
   ./gradlew assembleDebug
   ```

3. Build an optimized release APK:

   ```bash
   ./gradlew assembleRelease
   ```

---

## Repository structure

```text
TempOrigin/
├── app/
│   ├── src/main/
│   │   ├── java/com/originos/temporigin/
│   │   │   ├── MainActivity.kt
│   │   │   ├── SettingsActivity.kt
│   │   │   └── ThemeHelper.kt
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   ├── proguard-rules.pro
│   └── build.gradle.kts
├── build_apk.sh
├── gradle.properties
└── settings.gradle.kts
```

---

## Project and Telegram

- **Project author:** `tr1xx`
- **Telegram channel:** [@tr1xx_projects](https://t.me/tr1xx_projects)

Created for OriginOS users. Distribution and modification are welcome.
