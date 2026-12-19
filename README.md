<p align="center">
  <img src="assets/orsisystems.png" alt="OrsiSystems logo" width="104">
</p>

# LAMQ Studio

**Local AI inference and agentic development on Android.**

LAMQ Studio is an experimental OrsiSystems project that pairs a developer-created native inference engine with an on-device workspace for running language models, working through multi-step tasks and building small Android applications.

The project explores what resource-constrained consumer hardware can accomplish without relying on a cloud model API. It is human-directed and developed with AI coding assistance.

## What Studio 22.0 brings

| Capability | Scope |
| --- | --- |
| Local inference | ARM64 native engine, shared model directory; model weights not included |
| Persistent mode | Multi-pass tasks, checkpoints, pause/resume, configurable run limits |
| Agentic tools | Workspace files, Java compilation, scripts and approved web requests |
| On-device APK creation | Small Java Android apps, compilation, DEX conversion, signing and export |
| Policy experimentation | Staged controller edits, test cases, Apply/Undo and separate Lab APKs |
| Voice | Turn-based Android speech recognition and text-to-speech |
| Performance evaluation | Device-side paired CPU decode comparison for the supported preset |

These capabilities are present in the supplied build and its documentation. End-to-end device behavior remains experimental.

## How it works

```mermaid
flowchart TD
    U[User goal] --> UI[Android Studio UI]
    UI --> C[Persistent task controller]
    C <--> E[Native ARM64 inference engine]
    E <--> M[Locally stored model files]
    C --> A{Tool request}
    A --> W[Local workspace and scripts]
    A --> B[Approved web reader]
    A --> F[Java compiler and APK signer]
    A --> P[Staged policy and Lab build]
    W --> R[Tool result]
    B --> R
    F --> R
    P --> R
    R --> C
    C --> Q[Checkpoint or user review]
```

## Availability

This repository is the public project showcase. The 22.0 experimental APK is prepared for release after distribution checks and physical-device validation. No model weights, signing keys, complete engine source or proprietary build materials are hosted here.

See [installation notes](docs/INSTALLATION.md) for requirements and the expected first-run workflow.

## Validation and transparency

The supplied build archive passed ZIP integrity and SHA-256 checks during preparation. Prior build notes report compiler/signing and simulated controller tests; those tests were not independently repeated for this showcase.

Full device testing, sustained throughput, memory and thermal profiling, realistic agentic success rates, and voice behavior remain to be characterized. No tokens-per-second benchmark is claimed here until the methodology and measurements are available.

- [Architecture and limitations](docs/ARCHITECTURE.md)
- [Benchmark protocol](docs/BENCHMARKS.md)
- [22.0 release notes](docs/RELEASE-22.0.md)
- [Third-party attribution](docs/ATTRIBUTION.md)

## Roadmap

- [ ] Complete end-to-end tests on an ARM64 Android phone.
- [ ] Publish reproducible inference speed, memory and thermal benchmarks.
- [ ] Quantify persistent task completion and recovery.
- [ ] Expand the agentic tool test suite.
- [ ] Evaluate policy changes against fixed task sets.
- [ ] Explore engine optimization and model adaptation.

## Ownership and development

Developed by OrsiSystems using AI-assisted software development. The inference engine was created by the project developer. Third-party components retain their respective notices and licenses. This repository does not grant a software redistribution or modification license for the proprietary project.

**Build. Measure. Learn. Iterate.**
