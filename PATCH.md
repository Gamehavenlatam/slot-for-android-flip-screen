# Flip Screen patch for slot. for Android 3.3.1

This repository is an **unofficial** build of [slot. for Android](https://github.com/Baggio94/slot-for-android)
with one added feature: an optional **Flip Screen** setting that turns the whole
display 180 degrees, for handhelds whose panel is mounted upside-down.

It is based on the official **v3.3.1** source tree (commit `ee744b8`) and keeps
all 23 emulation cores and the rest of the app unchanged.

## The feature

- New row in **Settings > Interface > Flip Screen** with values **ON / OFF**.
- Applies immediately, without recreating the activity (`configChanges` already
  handles orientation and screen size).
- Persisted in the native `Settings` file and mirrored in `SharedPreferences`,
  so the app starts in the chosen orientation before the first native frame.
- Default is **OFF** (normal landscape), so existing installations are unaffected.
- Square panels (for example the RG Rotate) keep `NOSENSOR`; there is no
  landscape orientation to turn there.
- The display rotation is driven by `MainActivity.requestedOrientation`
  (`REVERSE_LANDSCAPE` / `LANDSCAPE`); the native engine is the source of truth.

## Files changed

| File | Change |
| --- | --- |
| `crates/slot-android/src/settings.rs` | `flip_screen` field, default `false`, `FLIP_SCREEN_KEY`, `change()` arm |
| `crates/slot-android/src/runtime.rs` | Interface row 194, ON/OFF face, `INTERFACE_PAGE_ROWS/KEYS`, `SCREEN_FLIPPED` atomic |
| `crates/slot-android/src/runtime/jni_exports.rs` | `Java_fyi_slot_konkr_MainActivity_nativeScreenFlipped` |
| `android/app/src/main/java/fyi/slot/konkr/MainActivity.kt` | `applyScreenFlip()` / `syncScreenFlip()`, startup mirror |
| `android/app/src/main/AndroidManifest.xml` | Label `slot. rev` |
| `android/app/build.gradle.kts` | Debug suffix `.rev` / `-rev` for side-by-side builds |

## Build

The build follows the upstream instructions (JDK 17, Android SDK 35, NDK 27,
Rust with the `aarch64-linux-android` target, `cargo-ndk`):

```sh
cargo ndk -t arm64-v8a -o android/app/src/main/jniLibs build --release -p slot-android
cd android && gradle assembleDebug
```

The resulting APK uses the `fyi.slot.konkr.rev` package id and is signed with a
local test key. The prebuilt universal core libraries were taken unmodified from
the official v3.3.1 ARM64 APK.

## Install

```sh
adb install -r slot-for-android-3.3.1-arm64-flip-screen.apk
```

Then open **Settings > Interface > Flip Screen** and set it to **ON**.

## License

slot. for Android is licensed under the **GNU General Public License v3.0**.
This modified source is distributed under the same license; see `LICENSE`.
This is not an official release and is not affiliated with the upstream author.

---

### Resumen en español

Repositorio **no oficial** de slot. for Android **v3.3.1** con una opción nueva:
**Ajustes > Interfaz > Flip Screen (ON/OFF)**, que gira toda la pantalla 180°
para consolas con el panel montado al revés. Se aplica al instante, se guarda
entre reinicios y no afecta a los 23 núcleos. Por defecto está en OFF.
