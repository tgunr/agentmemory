---
type: CommandRun
title: Extract and test tear_down_ollama function from tq_switch.sh
description: Ran in /Users/davec/MCP_Local/turboquant-mlx-work; ollama still running after teardown
resource: agentmemory://observation/obs_mta8okh2_3fdcbc4cc059
tags: ["shell script extraction", "awk text processing", "ollama daemon teardown", "launchd LaunchAgents", "process killing with pkill", "commandrun"]
timestamp: 2026-08-26T15:19:02.815408+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

The agent extracted the OLLA_LA variable and tear_down_ollama function from tq_switch.sh using awk, saved the result to /tmp/td2.sh, and executed it. Despite the teardown function unloading the launchd plist and killing ollama-related processes, ollama serve remains running afterward, indicating the teardown is incomplete or ollama restarts automatically.

## Facts
- OLLA_LA=/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist
- Extracted tear_down_ollama() function includes launchctl unload, pkill for ollama serve/llama-server/Ollama app, and sleep 2
- Function extracted via awk from tq_switch.sh and saved to /tmp/td2.sh
- After running tear_down_ollama, pgrep confirms ollama serve is still running (YES)
- Source script path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh

## Concepts
- shell script extraction
- awk text processing
- ollama daemon teardown
- launchd LaunchAgents
- process killing with pkill

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/tmp/td2.sh`

_Importance: 4 · Confidence: 1_
