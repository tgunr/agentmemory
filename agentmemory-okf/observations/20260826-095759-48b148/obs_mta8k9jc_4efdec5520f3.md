---
type: file_edit
title: Add Ollama teardown to tq_switch.sh stop case
description: Patch to tq_switch.sh extends stop to kill Ollama on port 11434
resource: agentmemory://observation/obs_mta8k9jc_4efdec5520f3
tags: ["shell script patch", "launchd plist teardown", "Ollama process kill", "tq-switch stop", "file_edit"]
timestamp: 2026-08-26T15:15:42.016406+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A patch was applied to tq_switch.sh to ensure the stop command fully tears down Ollama, which is not managed by the TurboQuant launchd plist and otherwise lingers on port 11434. The new tear_down_ollama function unloads the Ollama launchd plist and pkills ollama serve, llama-server, and Ollama processes, then the stop case verifies port 11434 is free and warns if not.

## Facts
- Modified /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Added OLLA_LA variable pointing to /Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist
- Added tear_down_ollama() function that unloads Ollama plist and kills ollama serve, llama-server, and Ollama.app processes
- stop case now calls tear_down_ollama and checks port 11434 with lsof, warning if Ollama still listens
- Updated usage header and stop echo message to reflect Ollama teardown
- Lint skipped: no linter for .sh files

## Concepts
- shell script patch
- launchd plist teardown
- Ollama process kill
- tq-switch stop

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
