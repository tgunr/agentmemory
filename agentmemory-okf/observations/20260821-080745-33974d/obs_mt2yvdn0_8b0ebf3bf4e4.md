---
type: Search
title: Session search: /classify, /route, /optimize slash commands
description: Found prior session "Investigate missing /classify skill" (Aug 13, 2026)
resource: agentmemory://observation/obs_mt2yvdn0_8b0ebf3bf4e4
tags: ["slash commands", "MCP server selection", "model routing", "token optimization", "Kilo fm_router", "hermes skills", "search"]
timestamp: 2026-08-21T13:10:01.161990+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

A session search surfaced a prior investigation where the user's /classify skill had gone missing. The session established three related slash commands: /classify optimizes the MCP tool surface via a Kilo FM classifier, /route optimizes model/provider selection via router.py, and /optimize is a newer dedicated skill. /classify was never tracked in the skills git repo, explaining its disappearance.

## Facts
- /classify is a user-created skill that went missing; it classifies a prompt and selects which MCP servers to enable/disable to reduce token usage
- /classify uses Kilo's on-device fm_router binary (trained FM classifier over 8 fixed labels) and outputs label, confidence, suggested server set
- /route is the model-selection-routing skill that picks which model/provider should run a task via router.py keyword scoring + (task_type, difficulty) table + live Ollama availability overlay (models.yaml registry)
- /optimize is a dedicated skill at ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md, now listed alongside /classify and /route in the slash command list
- /classify applies changes via apply_classify.py + hermes mcp reload after user accepts; /route is advisory only and does not edit config on disk
- No classify skill was ever tracked in the skills git repo across any profile; references found in hermes-agent source (classify_items.py cron helper)

## Concepts
- slash commands
- MCP server selection
- model routing
- token optimization
- Kilo fm_router
- hermes skills

## Files
- `~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
