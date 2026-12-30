# SDrive

**Your Telegram channels as cloud storage drives on Android and Desktop.**

SDrive is a Kotlin Multiplatform / Compose Multiplatform application built on TDLib (Android) and TDLight (Desktop). It stores files and folders in Telegram channels with optional end-to-end encryption, local Room caching, media streaming, and built-in file previews.

> Current version: **1.0.2** (versionCode `21`)

## Project Structure

The Gradle project (`settings.gradle.kts`) is organized into four modules:

| Module | Description |
| --- | --- |
| `:android` | Android app (`com.sdrive.app`, namespace `com.drdisagree.teledrive`, `minSdk = 26`, `compileSdk`/`targetSdk = 37`). Uses TDLib, Media3 ExoPlayer/Cast, LibVLC, Coil, Telephoto, Biometric, WorkManager, and Android `PdfRenderer`. |
| `:desktop` | JVM Desktop app built with Compose Multiplatform, TDLight, VLCJ, Apache PDFBox, `metadata-extractor`, and Coil. Includes Windows VLC bundling and Linux `.deb` / AppImage packaging tasks. |
| `:ui` | Shared Compose Multiplatform UI, navigation, ViewModels, themes, resources, and preview resolvers (`commonMain`, `jvmCommonMain`, `androidMain`, `desktopMain`, `desktopTest`). |
| `:shared` | Shared domain models, Room database (`androidx.room` + bundled SQLite), DataStore preferences, Paging 3, Koin DI, MIME utilities, crypto, and Telegram/transfer repositories. |

## Features in the Codebase

- **Telegram-backed drives**: Organizes files into folders and supports large split files via part tracking (`FilePartDao`).
- **Encryption**: Stream-based content encryption and optional encrypted thumbnail caching (`StreamCrypto`, `WrappedKeyRepository`).
- **Files & Gallery**:
  - Browse by folder or by category tabs (`FilesTypeTab`: Folder, Folders, and category-specific views) with grid/list modes, sorting, selection, move/copy/rename, and trash.
  - Gallery views for photos, videos, and documents with day/month grouping and album browsing.
- **Built-in Previews & Thumbnails**:
  - **Images**: Zoomable viewer (`telephoto`) with support for common image extensions (`jpg`, `jpeg`, `png`, `gif`, `webp`, `bmp`, `heic`, `heif`, `avif`, `tif`, `tiff`) even when a generic MIME type is reported.
  - **PDF**: Full PDF rendering via Android `PdfRenderer` (with zoom, double-tap, and links on Android 15+) and Apache PDFBox on Desktop, plus first-page PDF thumbnails (`AndroidThumbnailStore`, `DesktopThumbnailStore`, `FileThumbnail`). Detected by both `application/pdf` MIME type and `.pdf` extension.
  - **Documents & Spreadsheets**: Built-in readers for `DOCX`, `ODT`, `PPTX`, `ODP`, `XLSX`, `ODS`, `CSV`, `TSV`, `EPUB`, and `RTF`.
  - **Text & Code**: UTF-8 preview (up to 256 KB) with saved link preview cards.
  - **Archives & APKs**: ZIP entry listing (`zip4j`) and APK icon extraction.
- **Media Playback**:
  - Video playback via Media3 ExoPlayer and LibVLC (Android) or VLCJ (Desktop) with subtitle and audio language preferences.
  - Audio/music playback controller with background playback support.
  - Stream-before-download support for unencrypted and encrypted multi-part media.
- **Chromecast / Cast**: Media3 Cast integration on Android for video and image casting.
- **Android Integration**: Biometric lock, splash screen, WorkManager background transfers, and share/intent handling.
- **Localization**: Currently configured for English (`en`, via `localeFilters` in `android/build.gradle.kts` and `ui/src/commonMain/composeResources/values/`).

## First Run

SDrive requires your own Telegram API credentials from [my.telegram.org](https://my.telegram.org):

1. Open **API development tools** and create an application.
2. Copy the **api_id** and **api_hash**.
3. Enter them in SDrive and sign in with your Telegram account.

## Build & Run

Requires JDK 17 (`jvmToolchain(17)`).

### Android

```bash
./gradlew :android:assembleDebug
```

ABI splits are enabled by default (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`, plus universal APK). Output files are placed in `android/build/outputs/apk/debug/` named `SDrive-<version>-<abi>-debug.apk`.

To build for a single ABI:

```bash
./gradlew :android:assembleDebug -Pabi=arm64-v8a
```

To run unit tests:

```bash
./gradlew :android:testDebugUnitTest
```

### Desktop

```bash
./gradlew :desktop:run
```

To run shared and desktop tests:

```bash
./gradlew :shared:desktopTest :ui:desktopTest :desktop:test
```

## Key Dependencies

Managed in [gradle/libs.versions.toml](gradle/libs.versions.toml):

- Kotlin `2.4.20`, AGP `9.4.1`, Compose Multiplatform `1.12.0`
- Koin `4.2.2`, Room `2.8.5`, Paging `3.5.1`, DataStore `1.2.1`
- Media3 `1.11.1`, LibVLC `3.7.8`, VLCJ `4.12.1`
- Coil `3.6.3`, Telephoto `0.19.0`, Material Kolor `5.0.1`
- TDLib `1.8.56` (Android), TDLight `3.5.5+td.1.8.66` (Desktop)
- Apache PDFBox `3.0.5`, Zip4j `2.11.6`, ZXing `3.5.4`

## Origin & License

SDrive is based on [TeleDrive](https://github.com/Mahmud0808/TeleDrive) by Mahmud0808 (DrDisagree) and licensed under the Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.
