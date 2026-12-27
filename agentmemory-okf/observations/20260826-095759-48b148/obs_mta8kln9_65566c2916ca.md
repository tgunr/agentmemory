---
type: CommandRun
title: Verified tq_switch.sh syntax and ollama status
description: Pre-flight checks before modifying the stop script
resource: agentmemory://observation/obs_mta8kln9_65566c2916ca
tags: ["shell script syntax validation", "ollama server process management", "hermes config.yaml", "commandrun"]
timestamp: 2026-08-26T15:15:57.713402+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Ran pre-flight verification on tq_switch.sh: the script passes shell syntax validation, and /tq-stop still points at the same script in the hermes config. However, ollama is actively listening on port 11434 (PID 97267), contrary to the assumption it was down, so the stop script will not need to relaunch it.

## Facts
- bash -n syntax check on /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh returned SYNTAX OK
- /tq-stop entry found at line 679 of /Users/davec/.hermes/config.yaml
- ollama is LISTENING on TCP *:11434 with PID 97267 (/usr/local/bin/ollama serve)
- Ollama was expected to be down but is currently running

## Concepts
- shell script syntax validation
- ollama server process management
- hermes config.yaml

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
