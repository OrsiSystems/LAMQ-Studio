# Installation and first run

For the experimental 22.0 test build, once a release is available:

- Android 9 (API 28) or newer, ARM64 device.
- Compatible model files and tokenizer stored separately; sufficient available storage and memory.
- The Studio test APK has its own package name (com.yabba.lamq.studio). Preserve existing model data and signing keys.

Download the APK from the project's Releases page only after it is published and verify its checksum. Android may require permission to install apps from the selected source. If you do not trust the file or signature, do not install it.

Open Settings → Model and downloads → Model folder, choose the compatible existing model directory, save and reload. An app-specific test installation cannot access another app's private files. Shared-model access may require Android's broad file access; enable it only if needed on a test device.

For a simple tool demonstration, select Studio → Tools → Build a tap counter APK, review the prompt and run it. Persistent mode enables the tool loop. Inspect the source and generated APK before installing anything; an exported APK does not prove runtime correctness.

Voice uses Android recognition and speech synthesis; offline operation depends on installed service support.
