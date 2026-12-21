---
type: CommandRun
title: Verified tq_switch.sh syntax and switch region
description: bash -n passed; tear_down_ollama defined at line 93, called at line 134
resource: agentmemory://observation/obs_mta91bgw_aeca8053f1e5
tags: ["shell script", "bash syntax check", "Ollama model switching", "launchd KeepAlive plist reload", "tear_down_ollama", "commandrun"]
timestamp: 2026-08-26T15:28:57.677525+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Ran bash -n on tq_switch.sh to validate syntax, then grepped for tear_down_ollama and printed lines 97-138. The script defines tear_down_ollama at line 93 and calls it at line 134 during model switching: it tears down the current setup, kills Ollama to free RAM, writes the selected model path to a marker file, and reloads the launchd plist (or launches the serve script via nohup). This confirms the switch mechanism and call site for the Ollama teardown function.

## Facts
- File: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- bash -n syntax check returned OK (exit code 0)
- tear_down_ollama() defined at line 93
- tear_down_ollama invoked at line 134 in the model switch region
- Switch region runs: tear_down, tear_down_ollama, writes $MODEL to $MARKER, then launchctl load $LA or falls back to nohup turboquant-serve.sh logging to /Users/davec/Library/Logs/turboquant-serve.log
- Context window case: 8 and 14 use CTX=131072, 27 uses CTX=262144
- tear_down function (lines ~97-102) pkill's Ollama.app and sleeps 2 seconds

## Concepts
- shell script
- bash syntax check
- Ollama model switching
- launchd KeepAlive plist reload
- tear_down_ollama

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
