---
type: CommandRun
title: Deleted "develop" profile via hermes CLI
description: hermes profile delete develop -y
resource: agentmemory://observation/obs_mupxabdx_0f35328d5663
tags: ["hermes profile management", "profile deletion", "commandrun"]
timestamp: 2026-10-01T19:24:03.235608+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The "develop" profile, which used a local turboquant model and had 70 skills, was permanently deleted including its config, API keys, memories, sessions, skills, cron jobs, and command alias. The gateway was stopped as part of deletion. Remaining profiles were listed with warnings about shared email credentials across several profiles.

## Facts
- Profile "develop" deleted successfully (exit 0)
- Profile path was /Users/davec/.hermes/profiles/develop
- Model was /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 (turboquant)
- Profile had 70 skills
- Command alias /Users/davec/.local/bin/develop removed
- Gateway was running and was stopped
- Profile directory and wrapper both confirmed gone
- Remaining profiles: default, ai, cc, designer, ollama, personal, ranch, shop, systems
- Multiple profiles (ai, cc, ollama, ranch, shop, systems) share email credential with default, triggering warnings

## Concepts
- hermes profile management
- profile deletion

## Files
- `/Users/davec/.hermes/profiles/develop`
- `/Users/davec/.local/bin/develop`

_Importance: 5 · Confidence: 1_
