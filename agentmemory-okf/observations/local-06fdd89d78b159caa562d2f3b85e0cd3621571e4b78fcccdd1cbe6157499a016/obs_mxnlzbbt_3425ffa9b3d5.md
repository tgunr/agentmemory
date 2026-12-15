---
type: CommandRun
title: Inspect build stamp script and search usage
description: Analyzing build identification logic in desktop app
resource: agentmemory://observation/obs_mxnlzbbt_3425ffa9b3d5
tags: ["build metadata", "commit identity", "channel build", "artifact schema", "JavaScript build scripts", "commandrun"]
timestamp: 2026-12-14T18:31:08.825400+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 5
confidence: 1
---
# Summary

The user examined the logic for generating build stamps in the desktop application to understand how versioning and build identity are recorded. This included verifying how channel builds and commit builds are distinguished in the payload.

## Facts
- Inspected `scripts/write-build-stamp.mjs` lines 200-260.
- `buildStampPayload` function handles versioning, commit identity, and channel build validation.
- The script manages build metadata including commit hashes, branch names, dirty status, and source (channel-build vs commit-build).
- Search identified usage of "desktop-build-stamp" in `hermes_cli` and various tests.

## Concepts
- build metadata
- commit identity
- channel build
- artifact schema
- JavaScript build scripts

## Files
- `apps/desktop/scripts/write-build-stamp.mjs`
- `hermes_cli/gui_uninstall.py`
- `hermes_cli/bundle_migration/launchers.py`
- `tests/hermes_cli/test_bundle_migration.py`

_Importance: 5 · Confidence: 1_
