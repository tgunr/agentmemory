---
type: Observation
title: Update Hermes memory with profile rename and cron bugfix
description: Registering workflow updates and bug reports to agentmemory
resource: agentmemory://observation/obs_mt8zdnjz_5a201e68c97d
tags: ["hermes profile rename", "cron drift_skip error", "TurboQuant MLX", "launchd service management", "inference provider pinning", "observation"]
timestamp: 2026-08-25T18:10:50.875869+00:00
source: agentmemory
session_id: 20260825_122540_dae1d0
importance: 6
confidence: 1
---
# Summary

The agent recorded two critical updates in the Hermes project memory: a planned profile migration from 'ollama' to 'local' and a bug report regarding failing cron jobs caused by unpinned inference configurations. These updates ensure the agent and system maintain context on infrastructure changes and known system errors.

## Facts
- Hermes profile 'ollama' needs renaming to 'local' because it now serves TurboQuant MLX on :8080/:8083.
- Profile rename requires updating launchd plist, directory structure, and hardcoded script references.
- Cron jobs are failing with RuntimeError [drift_skip] due to inference config drift (nous/hy3:free vs custom/qwen3-14b-tq4).
- Fix for cron drift requires pinning jobs to specific providers/models using 'hermes cron edit'.

## Concepts
- hermes profile rename
- cron drift_skip error
- TurboQuant MLX
- launchd service management
- inference provider pinning

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `~/.hermes/scripts/unfinished_session_audit.py`
- `~/.hermes/skills/configuration/hermes-config-layering/SKILL.md`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
