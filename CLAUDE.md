# Milano CloudStream plugin

CloudStream extension (Kotlin, Android library) that streams from KKPhim (phimapi.com).

## Structure
- `Milano/`: the plugin module
  - `build.gradle.kts`: plugin `version`, description, supported types
  - `src/main/kotlin/com/milano/KKPhimProvider.kt`: home page, search, load, links
  - `src/main/kotlin/com/milano/MilanoPlugin.kt`: registers the provider
- `build.gradle.kts`: shared Android/Kotlin config and dependencies
- `settings.gradle.kts`: auto-includes every top-level folder that has a `build.gradle.kts`
- `.github/workflows/build.yml`: CI build and publish

## Commands
Needs JDK 17 and the Android SDK (`ANDROID_HOME` or `local.properties`).
- Build, same as CI: `./gradlew make makePluginsJson`
- Output: `Milano/build/*.cs3` and `build/plugins.json`
- There is no automated test suite. Test by installing the plugin in CloudStream.

## Release
A push to `main` (other than `*.md`-only changes) makes CI build and force-push the result
to the `builds` branch, which CloudStream installs read. Never edit `builds` by hand.
Increase `version` in `Milano/build.gradle.kts` for every plugin change, or users get no update.

## Rules
- Do not rename the repo or the `builds` branch: installed apps use those URLs.
- Keep AGP, Kotlin and Gradle versions in line with the CloudStream app (see comments in `build.gradle.kts`).
- Do not raise Jackson above 2.13.1 (breaks older Android TV / Fire TV devices).
