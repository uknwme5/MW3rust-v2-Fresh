# MW3rust v2.0.0 — Fresh Project Test Report

## Fresh project setup

| Check | Status | Result |
| --- | --- | --- |
| Fresh repository | PASS | `MW3rust-v2-Fresh` created and pushed to GitHub |
| Original repository | PASS | `MW3rust` and `LUDOrust` were not modified |
| Old generated APK artifacts | PASS | Removed from the fresh repository's initial source state |
| Baseline host unit tests | PASS | `10 passed; 0 failed` |
| Android physical launch test | BLOCKED | Requires direct on-device install and visual verification |
| Black-screen test | BLOCKED | Requires a signed APK plus a physical device session |

## Automated unit test results

- `cargo test --lib`: 10 passed, 0 failed
- Covered: pointer-ID multi-touch, same-finger fire/aim, HUD persistence, settings migration, save recovery, mission progression, combat, pacing, textures, and audio mixer behavior.

## Release gate

No APK can be called the fixed v2.0.0 release until:

1. The app opens with a visible menu.
2. Starting the campaign displays a visible 3D world rather than a solid/black screen.
3. Pause/resume, surface recreation, and app restore remain visible.
4. Movement and independent touch pointers remain functional.
5. The signed APK is verified, installed, and tested on vivo T2x 5G.
