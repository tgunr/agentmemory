---
type: CommandRun
title: Inspect agentmemory MCP config and observer enablement on mini.local
description: SSH diagnostic across hermes profiles
resource: agentmemory://observation/obs_mxu5ox9v_8b1f6541f4d4
tags: ["agentmemory MCP server", "hermes profiles", "observer plugin", "commandrun"]
timestamp: 2026-12-19T08:29:33.427110+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

Ran an SSH diagnostic on mini.local to verify agentmemory MCP server wiring and observer plugin status across hermes profiles. All five configs (root plus four profiles) have agentmemory_observer enabled, and the MCP entry points to the standalone build on localhost:3111. The secret hash was computed for cross-host comparison.

## Facts
- Root config ~/.hermes/config.yaml has agentmemory MCP server entry at line 460 pointing to /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, enabled true, lazy true
- agentmemory MCP env uses AGENTMEMORY_SECRET from ${AGENTMEMORY_SECRET} and AGENTMEMORY_URL http://localhost:3111
- Profiles containing agentmemory config: ctc, default, free, systems
- agentmemory_observer is enabled in root config and all four profiles (ctc, default, free, systems)
- AGENTMEMORY_SECRET hash (sha256) on mini.local: 059293d6598cb7f48b9e0e02c688835076a6c4c4849c0a5bdc02a13cb878e28d

## Concepts
- agentmemory MCP server
- hermes profiles
- observer plugin

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ctc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/free/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
