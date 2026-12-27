---
type: CommandRun
title: Inspect dist viewer and compare repo HEADs
description: Checked build output and latest commits across two agentmemory checkouts
resource: agentmemory://observation/obs_mrtm5alq_1023dddb8e87
tags: ["build artifacts", "repository comparison", "git HEAD", "commandrun"]
timestamp: 2026-07-20T19:24:10.859482+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

The terminal command listed the dist directory, located the built viewer index.html, and showed that the two agentmemory checkouts have different latest commits. This helps identify whether the davec checkout is stale relative to the AI checkout.

## Facts
- dist/ exists with built assets and dist/viewer/index.html
- /Volumes/AI/agentmemory HEAD is 3afe12d chore: point agentmemory-okf submodule at GitHub upstream
- /Volumes/davec/agentmemory HEAD is 6aeb4a8 chore: add agentmemory.code-workspace

## Concepts
- build artifacts
- repository comparison
- git HEAD

## Files
- `dist/viewer/index.html`

_Importance: 4 · Confidence: 1_
