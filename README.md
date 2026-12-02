# hermes-bin

Unmodified macOS (Apple Silicon) installers for [Hermes Agent](https://github.com/NousResearch/hermes-agent),
mirrored for installing on my own Mac mini. This is **not** the official distribution; use the
[upstream project](https://github.com/NousResearch/hermes-agent) and its
[website](https://hermes-agent.nousresearch.com/) for support and the latest builds.

License: Hermes Agent is under the [MIT License](LICENSE-MIT.txt) (copied from upstream, unchanged).

## What is here

| File | Where | Needs internet while installing? |
| --- | --- | --- |
| `HermesBundled-0.23.5+canary.20261201T024413Z-mac-arm64.dmg` (892 MB) | Release [`v0.23.5-canary.20261201T024413Z`](https://github.com/aston668334/hermes-bin/releases/tag/v0.23.5-canary.20261201T024413Z) | No. It already contains the agent, Python and dependencies. |
| `Hermes-Setup.dmg` (6.7 MB) | [`setup/`](setup/) and release [`setup-20260606`](https://github.com/aston668334/hermes-bin/releases/tag/setup-20260606) | Yes. It downloads the source and builds the app. |
| `install.sh` from tag `v0.23.5` | [`install/v0.23.5/`](install/v0.23.5/) | Yes. Command-line install only. |

Notes:

- The bundled DMG is a **canary (preview) build**. Upstream publishes no stable macOS bundle for v0.23.5.
  Upstream publishes no checksum for it; the `SHA256SUMS` here is what I downloaded on 2026-12-02
  (it matched the server's multipart ETag). It installs as `Hermes Agent Canary.app`.
- All builds need **macOS 13 or later on Apple Silicon (arm64)**. Both DMGs are signed by upstream:
  the bundle by `Developer ID Application: Nous Research Inc (763K57MW7Z)`, the setup app by
  `Developer ID Application: Brooklyn Nicholson (T2F6S8MF7C)`.
- Each folder and release has its own `SHA256SUMS`.

## Install on the Mac mini

### Option 1: bundled DMG (recommended, works offline)

```bash
gh release download v0.23.5-canary.20261201T024413Z -R aston668334/hermes-bin
shasum -a 256 -c SHA256SUMS
open HermesBundled-*-mac-arm64.dmg
```

Copy `Hermes Agent Canary.app` to Applications, then open it.

### Option 2: setup DMG (online)

```bash
gh release download setup-20260606 -R aston668334/hermes-bin
shasum -a 256 -c SHA256SUMS
open Hermes-Setup.dmg
```

### Option 3: command line only (online)

```bash
curl -fsSLO https://raw.githubusercontent.com/aston668334/hermes-bin/main/install/v0.23.5/install.sh
curl -fsSLO https://raw.githubusercontent.com/aston668334/hermes-bin/main/install/v0.23.5/SHA256SUMS
shasum -a 256 -c SHA256SUMS
bash install.sh --channel stable
```

Source: upstream tag `v0.23.5`, commit `a428f5344f777ccafe389c79d5b09384abef1437`.
