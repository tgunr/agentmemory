---
type: FileRead
title: Read Hermes config.yaml lines 60-84
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mta40r2q_994b6d3d1b42
tags: ["Hermes config", "exec commands", "TurboQuant MLX", "skills directory", "memory configuration", "fileread"]
timestamp: 2026-08-26T13:08:33.038211+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

Read a portion of the Hermes configuration file showing exec command definitions for managing a mini machine (suspend/resume) and TurboQuant MLX workload switching, plus skills and memory settings. The read was truncated, indicating more configuration exists beyond line 84.

## Facts
- File path: /Users/davec/.hermes/profiles/default/config.yaml
- Read lines 60-84 of 132 total lines; output truncated with hint to use offset=85
- Config defines exec commands: resume-mini (bash ~/.hermes/scripts/resume-mini.sh), tq08/tq14/tq27/tq-stop (bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with args 8/14/27/stop)
- skills.external_dirs set to ~/sources/hermes-knowledge/skills
- memory.memory_enabled set to true
- File size 3954 bytes, not binary or image

## Concepts
- Hermes config
- exec commands
- TurboQuant MLX
- skills directory
- memory configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
