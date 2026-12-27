---
type: CommandRun
title: Found and displayed suspend-mini.sh RAM management script
description: Hermes config references script; body shown from turboquant-mlx-work directory
resource: agentmemory://observation/obs_mta4bwih_8055e963278b
tags: ["shell script", "macOS RAM management", "Hermes profile config", "osascript process control", "commandrun"]
timestamp: 2026-08-26T13:17:13.429519+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A terminal command searched Hermes profile configs and printed the suspend-mini.sh script body. The script frees RAM on mini.local by quitting GUI applications while preserving Hermes, Finder, and background model servers like TurboQuant-MLX and MacMLX. It supports an optional --ollama flag to stop Ollama and a --dry-run mode for safety.

## Facts
- /Users/davec/.hermes/profiles/default/config.yaml line 57-58 maps suspend-mini to bash ~/.hermes/scripts/suspend-mini.sh
- Script body found at /Users/davec/MCP_Local/turboquant-mlx-work/suspend-mini.sh
- Script quits foreground GUI apps on mini.local except Hermes and Finder; Ollama and background model servers stay running by default
- --ollama flag stops Ollama server; --dry-run prints plan without changes
- Script refuses to run on non-mini.local hosts

## Concepts
- shell script
- macOS RAM management
- Hermes profile config
- osascript process control

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/suspend-mini.sh`
- `$HOME/.hermes/scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
