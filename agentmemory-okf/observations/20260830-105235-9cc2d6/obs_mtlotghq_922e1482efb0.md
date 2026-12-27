---
type: FileRead
title: Inspect model-switch skill SKILL.md and script
description: Read model-switch skill definition and script header
resource: agentmemory://observation/obs_mtlotghq_922e1482efb0
tags: ["model-switch skill", "model-selection-routing", "actuator pattern", "fileread"]
timestamp: 2026-09-03T15:36:12.731542+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The command inspected the model-switch skill. The SKILL.md loaded successfully and describes the skill as a thin actuator over the prompt-time router, reconciling /route (advisory) and /model-switch (actuator). The script file produced no visible content, suggesting it may be empty or located elsewhere.

## Facts
- SKILL.md exists at ~/.hermes/skills/autonomous-ai-agents/model-switch/SKILL.md
- Script at ~/.hermes/skills/autonomous-ai-agents/model-switch/scripts/model-switch.py produced no output (possibly empty or missing)
- Skill is "model-switch" v2.0.0 by Hermes Agent, MIT license
- Description: thin actuator over /route (model-selection-routing); applies router's priority-list pick for coding, general, or research categories
- Router's models.yaml is single source of truth; switch.py owns no registry or classifier, imports from model-selection-routing/scripts/router.py
- Surfaced as /model-switch plus zero-token /coding, /general, /research via quick_commands in config.yaml

## Concepts
- model-switch skill
- model-selection-routing
- actuator pattern

## Files
- `~/.hermes/skills/autonomous-ai-agents/model-switch/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/model-switch/scripts/model-switch.py`

_Importance: 4 · Confidence: 1_
