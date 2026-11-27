# Kotlin Android builds and releases

The [Android APK workflow](../.github/workflows/android-release.yml) runs
`:app:assembleRelease` with Gradle and verifies the APK signature on every
branch push. **Actions → Android APK (Kotlin) → Run workflow** also runs a build
check for the selected branch. Merge the workflow update into any existing
branches that need the new checks.

A successful push to `main`, including when a pull request is merged, publishes
a GitHub release with the APK and `SHA256SUMS.txt`. GitHub Actions creates the
release tag using `versionName` from `app/build.gradle.kts` and the first 12
characters of the commit SHA. For example, a main commit `0123456789ab` with
version `2.0.6` produces `kotlin-v2.0.6-0123456789ab` and
`Sortify-kotlin-v2.0.6-0123456789ab.apk`. The commit suffix lets each merge
publish its own release when the version stays the same. A version with
a suffix such as `-beta.1` publishes as a prerelease.

## Signing and installation

Gradle signs the release APK with a debug key for sideloading. Fresh CI runners
can generate different debug keys. An APK can update an existing install only
if both use the same signing key. Uninstalling the existing app clears its local
data. Store distribution requires a release signing configuration. See
[Android app signing](https://developer.android.com/studio/publish/app-signing).

For a local release APK, run

```powershell
.\gradlew.bat :app:assembleRelease
```

The APK is written to `app/build/outputs/apk/release/app-release.apk`.
