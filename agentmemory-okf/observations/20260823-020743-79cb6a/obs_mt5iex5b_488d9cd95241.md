---
type: CommandRun
title: Investigated Hermes desktop build and update checkout logic
description: Diagnostic terminal search of desktop config, CLI helpers, and update code.
resource: agentmemory://observation/obs_mt5iex5b_488d9cd95241
tags: ["Hermes desktop", "Electron desktop app build", "apps/desktop", "content hash build stamp", "git checkout branch switching", "stale module cache purge", "electron-builder", "commandrun"]
timestamp: 2026-08-23T07:52:37.964994+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command searched the desktop config, CLI helpers, and update code to understand how Hermes desktop is built and how updates switch branches. Findings show content-hash/build-stamp logic for apps/desktop and guarded checkout logic that can skip updates on stale or unresolvable branch state.

## Facts
- ~/.hermes/config.yaml has a desktop section at line 801, desktop-commander at line 820, and dependency '@wonderwhy-er/desktop-commander' at line 824.
- hermes_cli/main.py contains desktop helpers such as _desktop_dist_exists, _compute_desktop_content_hash, _desktop_build_needed, _write_desktop_build_stamp, _desktop_packaged_executable, _ensure_desktop_exe_launchable, _purge_electron_build_cache, and _rollback_desktop_from_backup.
- Desktop content hashing covers apps/desktop excluding paths matched by .gitignore; source mode builds to apps/desktop/dist, and packaged apps ship the same layout.
- hermes_cli/update_cmd.py includes branch/checkout logic: it can skip an update when the checkout is parked on a branch, clean-tree switching is safe, and it fails closed if a pre-pull SHA is unresolvable in a shallow checkout or ZIP swap.
- The update code notes a 2026-08-17 incident where Teknium's checkout sat on a stale feature branch; branch summary decoration is designed not to raise.
- Build/update comments indicate desktop dependencies are installed under apps/desktop/node_modules rather than hoisted to the repo root, with electron-builder configured via apps/desktop/package.json.

## Concepts
- Hermes desktop
- Electron desktop app build
- apps/desktop
- content hash build stamp
- git checkout branch switching
- stale module cache purge
- electron-builder

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 5 · Confidence: 1_
