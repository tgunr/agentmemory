---
type: CommandRun
title: Restored MCP server config to agentmemory + context7 only
description: Ran apply_classify.py --enable agentmemory context7 --apply after backing up config
resource: agentmemory://observation/obs_mtfac93d_0d376a98acf1
tags: ["MCP server configuration", "feature flag toggling", "config backup and restore", "commandrun"]
timestamp: 2026-08-30T04:04:18.308722+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The agent backed up the default Hermes MCP config, then re-applied the original enabled server set (agentmemory + context7, everything else off) using apply_classify.py. The script flipped 24 server flags, notably enabling context7 and disabling brave-search. Verification confirmed only agentmemory and context7 remain enabled.

## Facts
- Backed up /Users/davec/.hermes/profiles/default/config.yaml to /tmp/default-config-pre-optimize-restore.yaml
- Ran python3 apply_classify.py --enable agentmemory context7 --apply with HERMES_HOME set
- Planned changes: context7 enabled=False->True, brave-search enabled=True->False
- Wrote config.yaml with 24 server flags flipped
- Verified final enabled servers: ['agentmemory', 'context7']
- Exit code 0, no errors

## Concepts
- MCP server configuration
- feature flag toggling
- config backup and restore

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/tmp/default-config-pre-optimize-restore.yaml`

_Importance: 5 · Confidence: 1_
