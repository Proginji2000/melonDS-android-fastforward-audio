# Continuous integration

The frontend and core are public. Checkout uses the read-only workflow token with credential persistence disabled. No personal token is required. Review the pinned submodule commit before changing it.

## CI environment

The workflow matches the project configuration:

- Java 21
- Android compile/target SDK 36
- NDK `28.0.13004108`
- CMake `3.22.1`
- ABIs: `armeabi-v7a`, `arm64-v8a`, `x86_64`

## Validation steps

The workflow:

1. starts on manual dispatch, push or pull request targeting `thor-fastforward-audio`;
2. checks out the Android repository and recursive submodules;
3. verifies that `melonDS-android-lib` exactly matches the gitlink recorded by the parent commit;
4. runs `:app:testGitHubProdDebugUnitTest --rerun-tasks`;
5. builds `:app:assembleGitHubProdDebug`;
6. builds `:app:buildCMakeRelWithDebInfo`;
7. uploads the unsigned/debug APK as a workflow artifact for 14 days.

No keystore is used. The workflow does not create GitHub releases, modify tags, publish to the Play Store or upload anything outside GitHub Actions artifacts.
