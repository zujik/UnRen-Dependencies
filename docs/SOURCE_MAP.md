# Source map (mirror vs UnRen-Desktop)

## Important: Lurmel ships Python inside .bat files

The [UnRen-forall](https://github.com/Lurmel/UnRen-forall) GitHub repo and release zip
contain **batch launchers only** (`UnRen-current.bat`, etc.). Tools like `detect_rpa_ext.py`
and `altrpatool.py` are **base64-embedded** in those bats at runtime — they are not loose
files in the zip.

UnRen-Desktop `tools/forall/` and `tools/altrpatool-py3/` are **decoded + patched ports**.
The mirror must use upstream sources below.

| Mirror staging path | Release archive | UnRen-Desktop working copy | Edited in mirror? |
|---------------------|-----------------|----------------------------|-------------------|
| `.mirror-staging/unrpyc-2.0.4/` | `unrpyc-2.0.4.tar.xz` | `tools/unrpyc-py3/` | **No** |
| `.mirror-staging/rpatool/` | `rpatool.tar.xz` | `tools/rpatool-py3/` | **No** — use codeberg, not bat embed |
| `.mirror-staging/unren-forall-scripts/` | `unren-forall-la_0.77.tar.xz` | `tools/forall/` | **No** — decode from bat |
| `.mirror-staging/unren-forall-la_0.77/` | (optional bat bundle) | — | **No** — bats + cfg only |
| `.mirror-staging/altrpatool-upstream/` | `altrpatool.tar.xz` | `tools/altrpatool-py3/` | **No** — from bat b64 |
| `.mirror-staging/rpyc-corrector-1.04/` | `rpyc-corrector-1.04.tar.xz` | `tools/rpyccorrect-py3/` | **No** — F95 original |

## Upstream download URLs

| Component | How to obtain |
|-----------|---------------|
| unrpyc 2.0.4 | `git clone --branch v2.0.4 https://github.com/CensoredUsername/unrpyc.git` |
| rpatool | `git clone https://codeberg.org/shiz/rpatool.git` |
| UnRen-forall la_0.77 | `git clone https://github.com/Lurmel/UnRen-forall.git` — bats on `main`, or [release zip](https://github.com/Lurmel/UnRen-forall/releases/download/main/UnRen-forall-la_0.77-le_9.7.60-cu_9.7.80.zip) |
| forall Python scripts | `UnRen-Desktop/scripts/extract-unren-forall-b64.py` on `UnRen-current.bat` |
| altrpatool | Copy `altrpatool.py` from decoded forall scripts (last b64 block in bat = py3 path) |
| rpycCorrector 1.04 | [F95zone thread](https://f95zone.to/threads/rpyccorrector-1-04-rpyc-signature-corrector-formerly-sigcorrector.26320/) |

## Clone vs zip for UnRen-forall?

**Use the clone** — the five release `.bat`/`.txt` files are on `main` at repo root.

Optionally **download the release zip** (same files, exact release artifact) from
`UnRen-link.txt` / GitHub Releases — it is **not** checked into the git tree.

Build procedure: `UnRen-Desktop/docs/MIRROR_SETUP.md` and
`UnRen-Desktop/scripts/package-mirror-release.sh`.
