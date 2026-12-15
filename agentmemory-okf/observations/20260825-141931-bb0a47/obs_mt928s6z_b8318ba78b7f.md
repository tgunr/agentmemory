---
type: FileRead
title: Read turboquant configuration details from SKILL.md
description: Reviewing provider wiring and port conventions
resource: agentmemory://observation/obs_mt928s6z_b8318ba78b7f
tags: ["local model providers", "YAML configuration", "mutual exclusion script", "profile-scoped slash commands", "turboquant-mlx", "fileread"]
timestamp: 2026-08-25T19:31:02.454000+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The user read the SKILL.md file to understand how to configure the turboquant provider, manage port conflicts, and handle profile-specific slash commands. This information is critical for troubleshooting model availability and connection timeouts.

## Facts
- Turboquant provider uses absolute filesystem paths as model IDs.
- Port conventions: 14B model uses :8080, 27B model uses :8083.
- A mutual exclusion script exists at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh to prevent memory exhaustion on 32GB Macs.
- Slash commands like /tq14 or /tq27 must be defined in per-profile config.yaml, not global config.
- A known pitfall: /health endpoint may return OK while /v1/chat/completions stalls due to timeouts.

## Concepts
- local model providers
- YAML configuration
- mutual exclusion script
- profile-scoped slash commands
- turboquant-mlx

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
