---
type: file_edit
title: Updated tq_switch.sh comments about Ollama teardown behavior
description: Clarified /tq-stop vs model-switch commands regarding RAM management
resource: agentmemory://observation/obs_mta90jtz_4af6089fbba6
tags: ["shell script documentation", "Ollama RAM management", "Mac unified memory", "file_edit"]
timestamp: 2026-08-26T15:28:21.860052+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

Updated shell script comments to clarify the difference between /tq-stop and model-switch commands. The edit explains that switching models also tears down Ollama to free unified memory, while /tq-stop keeps Ollama running for roleplay use cases. This prevents confusion about RAM management on memory-constrained Mac systems.

## Facts
- Modified /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Added comment explaining model-switch commands (/tq08, /tq14, /tq27) tear down Ollama to free RAM
- Added comment explaining /tq-stop leaves Ollama running because it's used for roleplay
- Patch operation succeeded; lint status skipped (no linter for .sh files)

## Concepts
- shell script documentation
- Ollama RAM management
- Mac unified memory

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
