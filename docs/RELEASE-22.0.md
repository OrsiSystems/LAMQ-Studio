# LAMQ Studio 22.0 — experimental preview

Release status: draft, awaiting publishing approval.

- Persistent task execution with checkpointing and recovery.
- Agentic workspace, local Java/DEX build and APK export.
- Approval-based web reading and selected Android actions.
- Limited editable controller policy, tests and a separately built Lab candidate.
- Turn-based speech input/output and paired CPU speed comparison.

**Artifact SHA-256 (original test build)**

```text
2240c56977580e4d83f3034dc14ad3ba2fd4d5b9111b057330dad17fcea8856f
```

## Known limitations

The original APK uses a test signature, and a locally re-signed build cannot replace it in place using a different signing key. The supplied archive describes previous compiler, signing and simulated controller tests; a software-emulator WebView test encountered a renderer crash. The recovery path and full physical ARM64 inference workflow remain unverified in the supplied record. No measured device throughput is claimed here.

The release is not a production app and is not a full Android SDK, model-training system, or unrestricted autonomous device operator.
