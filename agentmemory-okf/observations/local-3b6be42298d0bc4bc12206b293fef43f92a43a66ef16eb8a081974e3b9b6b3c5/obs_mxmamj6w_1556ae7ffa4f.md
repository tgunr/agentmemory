---
type: CommandRun
title: Inspect hermes-desktop restore symlink and tools directory
description: Verification of restore-hermes-desktop tooling and available hermes tools
resource: agentmemory://observation/obs_mxmamj6w_1556ae7ffa4f
tags: ["hermes-desktop restore", "symlink entrypoint", "tool inventory", "commandrun"]
timestamp: 2026-12-13T20:25:30.536123+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Inspected the hermes-desktop restore entrypoint and confirmed it points to a restore-local-build.sh script in the hermes-desktop skill scripts directory, which currently only contains probe_gateway.py. Also enumerated installed hermes tools, which include browser automation, multiple chromium/cua-driver/node/python versions, and build utilities. This establishes the available tooling baseline for desktop restoration work.

## Facts
- ~/.hermes/bin/restore-hermes-desktop is a symlink to ~/.hermes/skills/software-development/hermes-desktop/scripts/restore-local-build.sh
- scripts directory contains only probe_gateway.py (4289 bytes, mode 600)
- ~/.hermes/tools contains agent-browser, chromium, cua-driver, ffmpeg, just, llamacpp-metal, node, npm, pnpm, python, ripgrep binaries
- Command exited successfully (exit_code 0)

## Concepts
- hermes-desktop restore
- symlink entrypoint
- tool inventory

## Files
- `~/.hermes/bin/restore-hermes-desktop`
- `~/.hermes/skills/software-development/hermes-desktop/scripts/probe_gateway.py`

_Importance: 3 · Confidence: 1_
