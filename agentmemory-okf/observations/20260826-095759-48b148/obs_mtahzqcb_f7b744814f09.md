---
type: CommandRun
title: Checked Hermes profiles and TurboQuant directory existence
description: Verified available profiles, ai profile presence, TurboQuant working dir, and current session profile
resource: agentmemory://observation/obs_mtahzqcb_f7b744814f09
tags: ["Hermes profiles", "TurboQuant MLX", "directory structure", "commandrun"]
timestamp: 2026-08-26T19:39:40.185167+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list Hermes profiles, confirm the ai profile exists, verify the TurboQuant MLX working directory, and state the current session profile. The output confirms nine profiles are present, the ai profile directory exists, and the TurboQuant directory is accessible. This matters for understanding which AI profile context is active and where the MLX working directory lives.

## Facts
- Profiles present: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- ai profile exists at /Users/davec/.hermes/profiles/ai with drwx------@ permissions
- TurboQuant working directory exists at /Users/davec/MCP_Local/turboquant-mlx-work
- Current session profile is default per injected memory context

## Concepts
- Hermes profiles
- TurboQuant MLX
- directory structure

## Files
- `/Users/davec/.hermes/profiles/ai`
- `/Users/davec/MCP_Local/turboquant-mlx-work`

_Importance: 3 · Confidence: 1_
