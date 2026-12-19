# Architecture

Studio 22.0 is a binary-based extension of the earlier LAMQ Android application. The supplied archive contains the earlier compiled bridge and ARM64 inference library, along with editable Java, HTML, CSS, JavaScript and host build/test scripts for the Studio layer. It does not contain the complete native inference-engine source.

## Components

- Native inference engine: runs compatible locally stored models on an ARM64 Android device. Original project component created by the developer.
- Android bridge and WebView: connects the local interface to the engine and approved platform actions.
- Persistent controller: work/review/recovery passes, rolling checkpoint, configurable budgets and success requirements. The default run limit is 16 passes and 60 minutes, with at most 32 tool calls before a resume is needed.
- Tool workspace: bounded flat text storage, limited JavaScript worker utilities, and a small local Java build pipeline using ECJ, dx, Android stubs and APK signing.
- Web reader: approved public HTTPS requests, text extraction, no authenticated browsing or arbitrary screen control.
- Policy layer: tests and stages a limited controller policy. A separate Lab package can be built with a staged policy; the user chooses whether to install it or apply the policy.

## Scope and limitations

- Policy adaptation changes controller behavior and sampling controls, not neural-network weights. It is not a training or LoRA fine-tuning implementation.
- The on-device compiler targets a constrained Java Android subset, not a full Gradle/Android Studio environment. Generated apps request no permissions by default.
- Android may suspend or kill the app. Resume requires checking the last action; a checkpoint is not a guarantee of uninterrupted background execution.
- The base engine and model are separate from the Studio UI. No model weights are bundled.
- Local inference does not mean all features are offline: web requests require a connection, and Android speech services may use a network provider.
- Generated code should be reviewed before installation.
