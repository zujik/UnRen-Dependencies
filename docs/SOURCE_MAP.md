# Source map (mirror vs UnRen-Desktop)

| Mirror staging path | Release archive | UnRen-Desktop working copy | Edited in mirror? |
|---------------------|-----------------|----------------------------|-------------------|
| `.mirror-staging/unrpyc-2.0.4/` | `unrpyc-2.0.4.tar.xz` | `tools/unrpyc-py3/` | **No** — upstream tag only |
| `.mirror-staging/rpatool/` | `rpatool.tar.xz` | `tools/rpatool-py3/` | **No** |
| `.mirror-staging/unren-forall-la_0.77/` | `unren-forall-la_0.77.tar.xz` | `tools/forall/` | **No** — Lurmel tag scripts only |
| `.mirror-staging/altrpatool-upstream/` | `altrpatool.tar.xz` | `tools/altrpatool-py3/` | **No** — original embed, not py3 port |
| `.mirror-staging/rpyc-corrector-1.04/` | `rpyc-corrector-1.04.tar.xz` | `tools/rpyccorrect-py3/` | **No** — original v1.04, not py3 port |

## Upstream download URLs

| Component | URL |
|-----------|-----|
| unrpyc 2.0.4 | `git clone --branch v2.0.4 https://github.com/CensoredUsername/unrpyc.git` |
| rpatool | `git clone https://codeberg.org/shiz/rpatool.git` |
| UnRen-forall la_0.77 | https://github.com/Lurmel/UnRen-forall/archive/refs/tags/UnRen-forall-la_0.77-le_9.7.60-cu_9.7.80.zip |
| altrpatool | Extract from forall zip (embedded script) |
| rpycCorrector 1.04 | F95zone thread — local archive if available |

## forall zip to staging

After unzipping the forall tag archive, copy embedded scripts into
`.mirror-staging/unren-forall-la_0.77/` and the original altrpatool into
`.mirror-staging/altrpatool-upstream/`. Exact paths inside the zip follow
Lurmel's release layout — see UnRen-Desktop `tools/forall/ATTRIBUTION.md`.
