---
type: CommandRun
title: Inspected Hermes profiles quick_commands and skills
description: Listed 9 profiles and checked config.yaml route commands plus autonomous-ai-agents skills
resource: agentmemory://observation/obs_mt4i9lr3_760fdc8b7409
tags: ["Hermes profiles configuration", "quick_commands routing", "model-selection-routing", "YAML config structure", "commandrun"]
timestamp: 2026-08-22T15:00:43.741084+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A shell command enumerated all Hermes profiles and inspected their config.yaml quick_commands and skills directories. All profiles route through the same model-selection router script, but several have YAML formatting where the command argument "$1" is missing or split across lines. The autonomous-ai-agents skills folder is absent in every profile, suggesting the skill content has not been installed or linked.

## Facts
- Nine profiles exist under /Users/davec/.hermes/profiles/: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Every profile defines a route quick_command pointing to ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- Profiles ai, cc, develop, ollama, systems include "$1" on the route command line; default, personal, ranch, shop split the command across two YAML lines without "$1"
- The directory skills/autonomous-ai-agents/ is missing or empty in all profiles; no classify, optimize, or model-selection skill files found
- Command exited with code 0 and no error

## Concepts
- Hermes profiles configuration
- quick_commands routing
- model-selection-routing
- YAML config structure

## Files
- `/Users/davec/.hermes/profiles/*/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
