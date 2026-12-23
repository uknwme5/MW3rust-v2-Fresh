# MW3rust v2.0.0 — Fresh Project Known Issues

## Release blockers

1. **Android black-screen regression**: The source now has an immediate visible EGL boot frame, but prior builds 2.0.0 through 2.0.3 remain untrusted. This APK is not releasable until a physical-device launch test confirms a visible menu and a visible 3D frame, followed by pause/resume and rotation/lifecycle checks.
2. **No device UI automation in this session**: Automated host tests cannot prove on-device EGL or touch behavior. The target is vivo T2x 5G, API/Android version to be recorded on the first physical test.

## Development constraints

- The `MW3rust-v2-Fresh` repository starts from a clean source copy so previous APK artifacts cannot accidentally be packaged.
- The original `MW3rust` repository remains untouched.
- External `.glb` assets are not required for the baseline; visual assets are procedurally generated until a verified import pipeline is added.
- Full device performance, thermal behavior, battery drain, and sustained FPS remain unverified until physical testing.
