<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/logo-light.png">
    <img src=".github/assets/logo-light.png" alt="O Jornal Lusitano" width="374" height="64">
  </picture>
</h1>

**Portuguese newspapers, one tap away.**

[![CI/CD](https://github.com/Pexers/o-jornal-lusitano/actions/workflows/cicd.yml/badge.svg)](https://github.com/Pexers/o-jornal-lusitano/actions/workflows/cicd.yml)
[![Release](https://img.shields.io/github/v/release/Pexers/o-jornal-lusitano?label=APK)](https://github.com/Pexers/o-jornal-lusitano/releases/latest)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20%28API%2024%29-3DDC84?logo=android&logoColor=white)](#getting-started)
[![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)](code)

<a href="https://play.google.com/store/apps/details?id=com.pexers.ojornallusitano"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80"></a>

[**Download APK**](https://github.com/Pexers/o-jornal-lusitano/releases/latest/download/o-jornal-lusitano.apk) ·
[Releases](https://github.com/Pexers/o-jornal-lusitano/releases) ·
[Website & privacy policy](https://sites.google.com/view/o-jornal-lusitano/home) ·
[Report a bug](https://github.com/Pexers/o-jornal-lusitano/issues) ·
[Request a feature](https://github.com/Pexers/o-jornal-lusitano/issues)

</div>

---

O Jornal Lusitano is a lightweight **Android** app for reading popular
Portuguese newspapers in one place. Browse by category, keep your favourites
close, and open any publication straight in the built-in viewer.

- **All in one place.** Popular Portuguese outlets across General, Economy &
  Politics, Sports, Technology and Fashion, ready in one tap.
- **Private by design.** No sign-up, no ads, no tracking and no backend
  servers. Your favourites stay on your device.
- **Always up to date.** The newspaper list lives in
  [`docs/index.json`](docs/index.json) and syncs automatically once a day
  through GitHub Pages, so link updates reach the app without a new release.

| Light & dark mode | Navigation & in-app reader |
| :---: | :---: |
| <img src=".github/assets/browse.png" alt="Newspaper list in light and dark mode" width="400"> | <img src=".github/assets/reader.png" alt="Navigation drawer and built-in newspaper reader" width="400"> |
| *Browse, filter and star newspapers in light or dark mode.* | *Switch between Categories, Favourites and Recent, and read inside the app.* |

## Table of contents

- [Features](#features)
- [Getting started](#getting-started)
- [How it works](#how-it-works)
- [Building](#building)
- [License](#license)

## Features

- **Browse by category.** Filter newspapers across **All**, **General**,
  **Economy/Politics**, **Sports**, **Technology** and **Fashion**.
- **Instant search.** Tap the search icon to filter the current category by
  name as you type.
- **Favourites.** Star newspapers to save them to **Favourites**, remove them
  in edit mode, and pick up where you left off — the app remembers whether you
  last opened **Categories** or **Favourites**.
- **Recent history.** Jump back into the last 10 newspapers you opened, or
  clear the list in one tap.
- **Built-in reader.** Newspapers open in an in-app WebView with a loading bar,
  zoom controls, reload button, page back navigation and an offline screen.
- **Open externally or share.** Tap ⋮ on any favourite to open it in your
  browser or share its link.
- **Light and dark mode.** Follows your system theme automatically.
- **English and Portuguese.** Localized in English and European Portuguese
  (`pt-PT`).

## Getting started

Get O Jornal Lusitano on [Google Play](https://play.google.com/store/apps/details?id=com.pexers.ojornallusitano)
or download the [latest signed APK](https://github.com/Pexers/o-jornal-lusitano/releases/latest/download/o-jornal-lusitano.apk)
from [GitHub Releases](https://github.com/Pexers/o-jornal-lusitano/releases)
(Android 7.0 or newer). Open the app to browse the full list, star your
favourites, and tap any newspaper to read it inside the app.

## How it works

### Daily newspaper sync

The newspaper catalogue is served as static JSON from
[`docs/index.json`](docs/index.json) via GitHub Pages
(`pexers.github.io/o-jornal-lusitano`). A periodic WorkManager job refreshes it
once every 24 hours when battery isn't low and caches it locally in
`SharedPreferences`, falling back to the bundled
[`journals.json`](code/app/src/main/assets/journals.json) if no synced copy is
available yet.

### Customizing the newspaper list

Although focused on Portuguese press, the app can easily be adapted for any
country or publication list. Update [`docs/index.json`](docs/index.json) (and
the offline fallback in [`journals.json`](code/app/src/main/assets/journals.json))
with entries using `name`, `url`, and one of the supported categories
(`GENERAL`, `ECONOMY_POLITICS`, `SPORTS`, `TECHNOLOGY`, `FASHION`), then point
[`Network.kt`](code/app/src/main/java/com/pexers/ojornallusitano/utils/Network.kt)
to your GitHub Pages URL.

## Building

The Android project lives in [`code/`](code) and requires **JDK 17** and
**Android SDK platform 37** (`minSdk 24`, `targetSdk 37`). The wrapper uses
**Gradle 9.6.0** with **Android Gradle plugin 9.5.1** and its built-in Kotlin
support.

### Local CLI build

1. Install Android's [command-line tools](https://developer.android.com/studio#command-tools),
   set `ANDROID_HOME` to your SDK directory, and accept the SDK licenses:
   ```sh
   sdkmanager --licenses
   ```
2. Build a debug APK:
   ```sh
   cd code
   ./gradlew assembleDebug
   ```
3. To build a signed release Android App Bundle (`.aab`), place your keystore at
   `code/app/keystore.jks` and export the signing variables referenced in
   [`code/app/build.gradle`](code/app/build.gradle):
   ```sh
   export SIGNING_STORE_PASSWORD="..."
   export SIGNING_KEY_ALIAS="..."
   export SIGNING_KEY_PASSWORD="..."
   cd code
   ./gradlew bundleRelease --warning-mode all
   ```

### Automated CI/CD

The workflow in [`cicd.yml`](.github/workflows/cicd.yml) validates the
newspaper catalogues, runs unit tests, and builds a debug APK on every push and
pull request. On `main` (and manual runs), once checks pass, it computes the
next SemVer version from Conventional Commits since the last `v*` tag
(`feat!:` / `BREAKING CHANGE:` → major, `feat:` → minor, otherwise patch;
`versionCode = major * 1_000_000 + minor * 1_000 + patch`), decodes the
repository signing secrets (`KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`,
`SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`), builds a signed release APK
(`o-jornal-lusitano.apk`) and Play bundle (`o-jornal-lusitano.aab`), verifies
the APK signature with `apksigner`, publishes a GitHub Release with
`o-jornal-lusitano.apk` and `SHA256SUMS.txt`, and uploads the Play bundle and
R8 `mapping.txt` as a 90-day workflow artifact.

## License

Released under the [Apache License 2.0](LICENSE).

Made by [Pexers](https://github.com/Pexers). If O Jornal Lusitano keeps you in
the loop, consider giving it a ⭐.
