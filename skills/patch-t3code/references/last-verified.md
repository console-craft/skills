# Last verified custom builds

Paths are local to the build machine, not download URLs. An absent artifact or checksum mismatch is not a usable baseline. Update only the corresponding target after the full verification workflow passes.

| Target | Verified on | Stable tag | Upstream commit | Local artifact | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| macOS arm64 DMG | 2026-11-30 | `v0.1.13` | `bc0f04da94f64b5e487c598761a43b4cf06b2ac9` | `~/Downloads/T3-Code-Gruvcraft-0.1.13.PNOGBi/T3-Code-0.1.13-arm64.dmg` | `259fc31c4cf8229dc688d381cd0f1952b1f53edc4b856b57b4d237990ff7e0b3` |
| macOS arm64 ZIP | 2026-11-30 | `v0.1.13` | `bc0f04da94f64b5e487c598761a43b4cf06b2ac9` | `~/Downloads/T3-Code-Gruvcraft-0.1.13.PNOGBi/T3-Code-0.1.13-arm64.zip` | `d9dad893d3b1f64c3a048277d43313188914aa1316740bbd1b01e0ffc6a660d9` |
| Linux x86_64 AppImage | 2026-11-21 | `v0.1.11` | `59651c1761f6c63e9b6056839067066968e6a406` | `~/Downloads/T3-Code-Gruvcraft-0.1.11-linux-x86_64.HuNW9e/T3-Code-0.1.11-x86_64.AppImage` | `3078ec1a1fa0bddcd5fb1d20e84cc3b72e29d50256b6c5de57710475d3dd4a42` |

Both macOS bundles are ad-hoc signed, not notarized. Strict signature and integrity checks passed, as did isolated launch with light/dark chat, file preview, worker-rendered diff syntax and representative terminal ANSI colors. Composer and all ANSI slots passed focused tests. See `build.log`, `verify-bundles-final.log`, `tests.log`, and `SHA256SUMS` in the artifact directory.

The unsigned Linux AppImage was built in an Ubuntu 24.04 container to satisfy the glibc ceiling. Its payload and isolated launch passed on Fedora, including composer syntax and terminal ANSI in both appearances. See `build-ubuntu.log`, `appimage-smoke.log`, and `SHA256SUMS` in its artifact directory.
