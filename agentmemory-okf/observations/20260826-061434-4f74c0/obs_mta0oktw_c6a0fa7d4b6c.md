---
type: FileRead
title: Read hermes config: command aliases, skills dirs, memory settings
description: Lines 66-79 of 123 in default profile config.yaml
resource: agentmemory://observation/obs_mta0oktw_c6a0fa7d4b6c
tags: ["hermes config", "YAML configuration", "command aliases / exec commands", "memory settings", "external skills directories", "turboquant-mlx model switching", "fileread"]
timestamp: 2026-08-26T11:35:06.353618+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

The agent read a slice of the hermes default profile configuration to inspect command definitions (including the tq08 Ollama/model-switch script and a suspend-mini resume helper), external skills directory, and memory subsystem settings. This establishes how hermes commands and memory limits are configured for the profile.

## Facts
- Config file: /Users/davec/.hermes/profiles/default/config.yaml (123 lines, 3649 bytes)
- An exec-type command entry (partial, lines 66-67) has description "Relaunch GUI apps + restart Ollama that /suspend-mini stopped"
- tq08 is an exec command: `bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8`
- skills.external_dirs includes ~/sources/hermes-knowledge/skills
- memory settings: memory_enabled true, user_profile_enabled true, write_approval false, memory_char_limit 2200, user_char_limit 1375
- File was truncated; read hint suggests offset=80 to continue

## Concepts
- hermes config
- YAML configuration
- command aliases / exec commands
- memory settings
- external skills directories
- turboquant-mlx model switching

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/sources/hermes-knowledge/skills`

_Importance: 3 · Confidence: 1_
