---
type: file_edit
title: Added tq08 start/stop commands to Hermes config
description: Patched develop profile config.yaml with two new exec entries
resource: agentmemory://observation/obs_mt9u7y4m_d731ddddc398
tags: ["YAML configuration", "Hermes profile config", "exec command entries", "file_edit"]
timestamp: 2026-08-26T08:34:12.739474+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A patch operation added two new exec command entries (tq08 start and tq08-stop) to the Hermes develop profile config.yaml. The entries were inserted between the existing tq27 and reset entries. The modification succeeded with no lint errors, though a warning indicates the file was previously read with pagination.

## Facts
- Added tq08 entry: type exec, command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh start
- Added tq08-stop entry: type exec, command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh stop
- Entries inserted after tq27 and before reset in /Users/davec/.hermes/profiles/develop/config.yaml
- Patch applied successfully with lint status ok
- Warning: file was last read with offset/limit pagination (partial view)

## Concepts
- YAML configuration
- Hermes profile config
- exec command entries

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
