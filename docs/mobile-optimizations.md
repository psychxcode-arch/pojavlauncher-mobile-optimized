# Mobile Optimizations & Fixes (2026-12-25)

Based on `PojavLauncherTeam/PojavLauncher` (`v3_openjdk`, archived upstream), licensed under LGPL-3.0 (see `LICENSE`).
This repo is a derived work with the mobile fixes/tuning below applied on top.

## Fixes
- `PojavApplication.java`: crash-report `PrintStream` uses try-with-resources so the stream is always closed.
- `Tools.getFileName()`: `Cursor` is now always closed in a `finally` block; avoids cursor leaks when selecting files.
- `LocaleUtils.java`: replaced assignment to a statically imported field with a qualified `LauncherPreferences.PREF_FORCE_ENGLISH` assignment.

## Mobile performance / memory
- `AndroidManifest.xml`: added `android:largeHeap="true"` for the JVM-heavy game process.
- `PojavApplication.java`: `sExecutorService` pool size now scales with CPU cores (2..4) instead of always 4; added `onTrimMemory()` / `onLowMemory()` hooks.
- `MainActivity.java`: added `onTrimMemory()` / `onLowMemory()` hooks for the game process.
- `Tools.onMemoryPressure()`: conservative memory-pressure hint invoked by the hooks above.
- `LauncherPreferences.findBestRAMAllocation()`: lower, mobile-friendlier default RAM allocation per device tier (256 MB on <1 GB up to 2560 MB on >=8 GB) to reduce OOM and GC stalls.
- `LauncherPreferences.findBestResolution()`: slightly lower target side on powerful devices (1080 -> 960) to reduce rendered pixels (~19% fewer) while remaining adjustable in Settings.

## Build / verification setup (all missing prerequisites installed)
- Android SDK packages via `sdkmanager`: `ndk;25.2.9519653`, `build-tools;34.0.0`.
- JDK 17 (Gradle JVM) + a JDK 8 installation for the `:jre_lwjgl3glfw` Java 8 toolchain. Register the JDK 8 path locally via `org.gradle.java.installations.paths` in `gradle.properties` (machine-specific, not committed) or let Gradle auto-detect it.
- `app_pojavlauncher/libs/ltw-release.aar` downloaded from `PojavLauncherTeam/LTW` latest release (gitignored upstream).
- JRE components (`components/jre`, `jre-new`, `jre-21`) restored from the official `gladiolus` release APK (same artifacts upstream CI downloads as `jre8-pojav`, `jre17-pojav`, `jre21-pojav`; these directories are gitignored and not committed).
- `app_pojavlauncher/src/main/assets/language_list.txt` regenerated from the 51 `res/values-*` directories (matches `scripts/languagelist_updater.sh`).
- Verified on 2026-12-25:
  - `.\gradlew.bat :app_pojavlauncher:compileDebugJavaWithJavac` → **BUILD SUCCESSFUL** (only upstream Crowdin translation-string warnings).
  - `.\gradlew.bat :jre_lwjgl3glfw:build :app_pojavlauncher:assembleDebug` → **BUILD SUCCESSFUL in 6m 35s** (46 tasks; native C/NDK compiled with only upstream warnings).
  - APK: `app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk` (148.5 MB; `net.kdt.pojavlaunch.debug`, minSdk 21, targetSdk 34, ABIs arm64-v8a/armeabi-v7a/x86/x86_64, JRE 8/17/21 + LWJGL3 assets bundled).
  - A prebuilt copy of this APK is attached to this repository's GitHub Release for direct download.

## Build command
```powershell
$env:JAVA_HOME="<path-to-jdk17>"
$env:ANDROID_HOME="<path-to-android-sdk>"
.\gradlew.bat :jre_lwjgl3glfw:build :app_pojavlauncher:assembleDebug
```
Before building, fetch the prerequisites the same way upstream CI does (see `.github/workflows/android.yml`): `ltw-release.aar` into `app_pojavlauncher/libs/`, and the JRE artifacts into `assets/components/jre*`.
Output APK: `app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk`
