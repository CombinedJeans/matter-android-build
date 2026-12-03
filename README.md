# matter-android-build

Builds the Android Matter controller libraries (`CHIPController` etc., arm64) from the open-source
[connectedhomeip](https://github.com/project-chip/connectedhomeip) SDK using GitHub Actions.

- Contains only the build workflow; no application code.
- Steps and build image follow the SDK's own CI (`.github/workflows/full-android.yaml`).
- Output: workflow artifact `matter-android-arm64-<ref>` (jars, `jniLibs/arm64-v8a/*.so`, CHIPTool APK).

The Matter SDK is licensed under the Apache License 2.0; see the connectedhomeip repository.
