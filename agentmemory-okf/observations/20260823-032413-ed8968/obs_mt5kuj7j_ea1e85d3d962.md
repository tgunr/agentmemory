---
type: file_edit
title: Updated hook script path documentation in SKILL.md
description: kilo-agentmemory-integration skill documentation
resource: agentmemory://observation/obs_mt5kuj7j_ea1e85d3d962
tags: ["documentation update", "path migration", "hook scripts", "file_edit"]
timestamp: 2026-08-23T09:00:45.627973+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A patch tool updated SKILL.md to reflect the 2026-08-23 relocation of hook scripts from agentmemory-kilo-hooks/ to agentmemory-hooks/, including the rename of Hermes-facing okf_* scripts. The documentation now accurately records both the 2026-08-11 and 2026-08-23 moves. A warning notes the file was previously read partially via pagination.

## Facts
- Hook scripts moved from `/Volumes/AI/agentmemory-kilo-hooks/` to `/Volumes/AI/agentmemory-hooks/` in the 2026-08-23 rename
- Previous location was `/Volumes/AI/Servers/agentmemory-kilo-hooks/` moved in 2026-08-11 reorg
- `okf_*` scripts are Hermes-facing and renamed to `mirror-okf.sh`/`okf-bridge.py`
- Scripts include session-start.sh, session-end.sh, agentmemory-wrapper.sh, cleanup-stale-sessions.sh
- Scripts POST session/start + session/end to AM MCP at HTTP 127.0.0.1:3111
- Patch applied successfully; lint skipped for .md files
- Warning: file was last read with offset/limit pagination (partial view)

## Concepts
- documentation update
- path migration
- hook scripts

## Files
- `/Users/davec/.hermes/skills/integrations/kilo-agentmemory-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
