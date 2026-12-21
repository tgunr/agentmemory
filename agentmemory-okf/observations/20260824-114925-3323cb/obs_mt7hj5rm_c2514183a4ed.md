---
type: Observation
title: macOS TCC sandbox can block MCP server volume access
description: Retrieved troubleshooting skill for MCP Connection closed failures caused by macOS TCC volume restrictions.
resource: agentmemory://observation/obs_mt7hj5rm_c2514183a4ed
tags: ["macOS TCC sandbox", "MCP troubleshooting", "launchd service permissions", "JSON-RPC stdout pollution", "volume relocation", "observation"]
timestamp: 2026-08-24T17:03:28.495344+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 7
confidence: 1
---
# Summary

The skill explains that multiple MCP Connection closed failures on this machine share one systemic cause: the Hermes agent process tree is TCC-blocked from /Volumes/AI, while launchd-launched services can access it. The diagnostic ladder recommends testing the spawned binary directly instead of trusting directory listings, and distinguishing the volume issue from stdout JSON-RPC pollution or missing credentials. Relocating server assets off the blocked volume is required because the agent cannot read the source volume directly.

## Facts
- The skill macos-mcp-sandbox-troubleshooting version 1.0.0 by hermes fixes MCP Connection closed failures caused by macOS TCC volume blocks.
- Trigger is hermes mcp test returning Connection failed: Connection closed when the server command or args path is under a mounted volume such as /Volumes/AI or the symlinks ~/AI and ~/MCP that point to it.
- Root cause is that launchd-launched services can access /Volumes/AI while the Hermes agent tree cannot; the terminal backend runs as davec over ssh and Hermes spawns node and venv python3, so spawned binaries get EPERM operation not permitted when opening files there.
- A search_files directory listing of the volume can work and is misleading; directly opening a file with the spawned binary is the decisive proof.
- Accessible paths for the agent tree include /Users/davec, /Volumes/work, and /tmp; the symlink paths such as /Users/davec/AI/Servers/MCP/zen-mcp-server/server.py still resolve into the blocked /Volumes/AI volume.
- Look-alike failures are stdout banner pollution causing JSON-RPC json_invalid parse errors, and missing required environment variables X_API_URL, X_EMAIL, and X_PASSWORD for credential errors.
- The fix is to relocate server assets off the blocked volume; the agent cannot cp from /Volumes/AI because TCC blocks the source read, so the user must move the directory through a permitted workflow.

## Concepts
- macOS TCC sandbox
- MCP troubleshooting
- launchd service permissions
- JSON-RPC stdout pollution
- volume relocation

## Files
- `~/.hermes/config.yaml`
- `references/diagnostic-ladder.md`

_Importance: 7 · Confidence: 1_
