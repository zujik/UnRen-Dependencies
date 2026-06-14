# UnRen-Dependencies

Vendor mirror for [UnRen-Desktop](https://github.com/zujik/UnRen-Desktop).

This repository hosts **pristine upstream archives** and **license texts** so
UnRen-Desktop can re-fetch compliance files at runtime and avoid dead forum links.
It does **not** contain UnRen patches, py3 ports, or the `UnRen.sh` orchestrator.

## What is mirrored

| Release asset | Upstream | Upstream license |
|---------------|----------|----------------|
| `unrpyc-2.0.4.tar.xz` | [CensoredUsername/unrpyc](https://github.com/CensoredUsername/unrpyc) v2.0.4 | MIT |
| `rpatool.tar.xz` | [shiz/rpatool](https://codeberg.org/shiz/rpatool) | WTFPL |
| `unren-forall-la_0.77.tar.xz` | [Lurmel/UnRen-forall](https://github.com/Lurmel/UnRen-forall) tag `la_0.77` | GPL-3.0 |
| `altrpatool.tar.xz` | Embedded in UnRen-forall (original) | GPL-3.0 |
| `rpyc-corrector-1.04.tar.xz` | Anne O'nymous / F95zone v1.04 | BSD-2-Clause |
| `licenses/*.txt` | Copied from UnRen-Desktop `licenses/` (released as flat `*.txt` assets) | Per file |

**Patched working copies** live only in UnRen-Desktop (`tools/unrpyc-py3/`,
`tools/forall/`, `tools/altrpatool-py3/`, `tools/rpyccorrect-py3/`, etc.).

## This repo's license

The curation work (README, manifest, release index) is **GPL-3.0-only** — see
`LICENSE`. Each archived component remains under its own upstream license.

## Releases

Assets are published as GitHub Releases (`v1.0.0`, …). URLs are referenced from
UnRen-Desktop `manifest.json` → `dependencies`.

Build procedure (maintainer): `UnRen-Desktop/docs/MIRROR_SETUP.md` and
`UnRen-Desktop/scripts/package-mirror-release.sh`.

## Maintainer

Kijuz · GitHub: [zujik](https://github.com/zujik)
