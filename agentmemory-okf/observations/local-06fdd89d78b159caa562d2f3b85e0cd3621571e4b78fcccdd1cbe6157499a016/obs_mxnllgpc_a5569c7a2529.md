---
type: CommandRun
title: Inspect Hermes Agent Environment
description: Checking installation path, version, and dependencies
resource: agentmemory://observation/obs_mxnllgpc_a5569c7a2529
tags: ["Hermes Agent", "environment discovery", "git installation", "commandrun"]
timestamp: 2026-12-14T18:20:22.608560+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to locate the Hermes binary and verify its version and installation context. This established the environment configuration, including Python and SDK versions, and confirmed the git-based installation method.

## Facts
- Hermes Agent version is v1.0.3+162.g8dda6c9.dirty (2026.9.24)
- Binary location: /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Install directory: /Users/davec/.hermes/hermes-agent (installed via git)
- Python version: 3.14.9
- OpenAI SDK version: 2.54.0
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app

## Concepts
- Hermes Agent
- environment discovery
- git installation

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Applications/Hermes.app`

_Importance: 3 · Confidence: 1_
