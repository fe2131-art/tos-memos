# Memos for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Memos](https://usememos.com/) —
a lightweight, open-source, self-hosted note-taking app — for TerraMaster NAS devices running TOS 7.0+.

Memos is a lightweight, open-source, self-hosted note-taking app that brings your everyday thoughts together in a personal timeline. Capture quick notes, links and code snippets with Markdown and #tags — everything stays in the app's data folder on your NAS. Packaged from the official Memos Docker image (MIT license). On first use there is no account yet: open the web UI and sign up — the first account becomes the host (admin). No login is set up by default; keep the app on a trusted network until you create your account.

## Package contents

The submitted package (`memos-fe2131art.tar.gz`, attached to this repository's
Releases) follows the TOS 7 Application Development Guide, Chapter 9
(Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `memos-fe2131art.lang` | Multilingual listing text (26 languages) |
| `memos-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`neosmemo/memos:26.11.3` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. It starts as root and the image's own entrypoint drops the server process to UID 10001, uses no privileged mode and no host networking, and stores all
data under the TOS application data root (`DockerAppData/memos-fe2131art/`):

- `data/` — notes database and uploads (`/var/opt/memos`)

Web UI port: **18092** (host) → 5230 (container). A health check based on the image's own `wget` probes `/healthz`.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `memos_x86_64.tar.gz` — for x86_64 TNAS models
- `memos_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. On first use there is no account yet: open the web UI and sign up — the first account becomes the host (admin).

## Building the package

```bash
python3 build_packages.py --app memos --publisher "<your registered developer name>"
```

This regenerates `dist/memos/<platform>/memos-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://github.com/usememos/memos

## License & attribution

Memos is developed by Memos and contributors and is licensed
under the **MIT License**. The full upstream license text is included in
this repository as `upstream-LICENSE.txt`; the upstream source code is
available at https://github.com/usememos/memos.

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the MIT License as well. "Memos" is the name of the upstream
open-source project; this package is a community packaging of it for
TerraMaster TOS and is not an official Memos project release.
