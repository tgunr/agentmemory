---
type: subagent
title: Saved MCP server management lesson to agent memory
description: Hermes desktop MCP toggle procedure via /classify accept flow
resource: agentmemory://observation/obs_mtf43evm_6def81ead8ed
tags: ["Hermes MCP server management", "apply_classify.py", "profile config.yaml", "/reload-mcp", "subagent"]
timestamp: 2026-08-30T01:09:28.209280+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Saved a memory lesson documenting the correct procedure for toggling MCP servers via /classify or /optimize accept in the Hermes desktop: edit the active lit-house profile's config.yaml with HERMES_HOME set, then reload via `/reload-mcp now`. The lesson also warns that servers lacking an explicit `enabled:` key default ON through apply_classify.py, and that UI panel toggles may not persist the flag.

## Facts
- Lesson ID lsn_99ccd238226a2b08 saved with confidence 0.85 in project hermes-agent
- Edit the ACTIVE profile config.yaml matching the desktop lit-house profile, not root or other profiles
- Pass HERMES_HOME explicitly when editing the config
- After editing, run `/reload-mcp now` in the desktop chat
- Servers without an explicit `enabled:` key are skipped by apply_classify.py and default to ON
- To keep a server permanently on (e.g. agentmemory), `enabled: true` must be in config; panel toggle may not persist

## Concepts
- Hermes MCP server management
- apply_classify.py
- profile config.yaml
- /reload-mcp

## Files
- `none`

_Importance: 5 · Confidence: 1_
