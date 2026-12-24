# install.meridian.online

Thin Cloudflare Pages site that serves install scripts for Meridian tools.

## How it works

```
FineType release CI (tag push)
  └── repository_dispatch → this repo
        └── writes finetype.sh and finetype/index.html → Cloudflare Pages deploys
```

Each tool gets its own path:

| Path | Source repo | Script |
|------|------------|--------|
| `/finetype` | [meridian-online/finetype](https://github.com/meridian-online/finetype) | `scripts/install.sh` |
| `/finetype/win` | [meridian-online/finetype](https://github.com/meridian-online/finetype) | `finetype.ps1`, kept in this repository |
| `/brightfield` | [meridian-online/brightfield](https://github.com/meridian-online/brightfield) | `brightfield.sh`, kept in this repository |
| `/arc` | [meridian-online/arcform](https://github.com/meridian-online/arcform) | `scripts/install.sh` |

## Usage

```bash
# Install latest FineType
curl -fsSL https://install.meridian.online/finetype | bash

# Install specific version
curl -fsSL https://install.meridian.online/finetype | bash -s -- v0.6.11

# Install Brightfield (macOS only — Apple silicon and Intel)
curl -fsSL https://install.meridian.online/brightfield | bash

# Install Arc (macOS and Linux; no Windows build)
curl -fsSL https://install.meridian.online/arc | bash

# Install a specific Arc version
curl -fsSL https://install.meridian.online/arc | bash -s -- v0.2.0
```

FineType on Windows, from PowerShell:

```powershell
# Install latest FineType
irm https://install.meridian.online/finetype/win | iex

# Install specific version
& ([scriptblock]::Create((irm https://install.meridian.online/finetype/win))) 'v0.6.12'
```

## Deployment

Deployed to Cloudflare Pages at `install.meridian.online`. Rebuilds automatically on push to `main`.

## Adding a new tool

The installer is a convention, not a framework. FineType's and Arcform's release CI push their
scripts here; `brightfield.sh` and `finetype.ps1` are kept by hand in this repository. `update.yml` has a matrix leg for each of `finetype`, `brightfield` and `arc`,
and handles any tool via that matrix, but a leg stays inert until its tool sends a real dispatch.
Onboarding a tool needs three things:

1. **A matching release layout.** The tool's release CI must publish, per tag, a
   cross-platform asset set the install script can resolve by `uname`:
   `<tool>-<version>-<target>.tar.gz` (`.zip` on Windows) plus a `.sha256` sidecar for each
   asset — see any [finetype release](https://github.com/meridian-online/finetype/releases)
   for the canonical set (5 targets: macOS x86_64/aarch64, Linux x86_64/aarch64, Windows
   x86_64-msvc). Without this, `curl | bash` has nothing to download or checksum-verify.
   *(arcform follows this convention for four targets, macOS arm64 and x86_64 and Linux
   x86_64 and aarch64, with no Windows build; its release workflow dispatches from its first
   tag, v0.2.0. dovetail has no published releases yet, so there is nothing to onboard.)*
2. **A dispatch from the tool's release workflow.** On tag, base64 the generated script and
   `repository_dispatch` it here with type `update-install-script` and a payload of
   `{ script_base64, repo, tag }` — exactly as finetype's `release.yml` does.
3. **A matrix row in `update.yml`.** The handler is a tool matrix: each leg carries a `tool`
   name and the source `repo` it answers to. A dispatch acts on exactly the one leg whose
   `repo` equals `client_payload.repo`, writing `<tool>.sh` + `<tool>/index.html`; every other
   leg is inert. Onboarding a tool means adding a `{ tool, repo }` row to the matrix, then the
   serving routes (`_redirects`, `_headers`) and a row in the table above. No payload change is
   needed — the dispatch already sends `repo` (`${GITHUB_REPOSITORY}`), which selects the leg.
   Each `_headers` rule for a script path (the `.sh`, bare and trailing-slash forms, plus
   `.ps1` and `/win` for a tool with a Windows script) sets both
   `Content-Type: text/plain; charset=utf-8` and `X-Robots-Tag: noindex`: the scripts are not
   pages, and the noindex keeps search engines from listing them as pages they declined.
