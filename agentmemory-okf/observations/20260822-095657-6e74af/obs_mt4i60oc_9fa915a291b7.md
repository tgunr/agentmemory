---
type: CommandRun
title: Inspected Hermes model-selection-routing skill directory
description: Verified default vs develop profile skill locations
resource: agentmemory://observation/obs_mt4i60oc_9fa915a291b7
tags: ["Hermes skills directory structure", "model selection routing", "router.py script", "commandrun"]
timestamp: 2026-08-22T14:57:56.456590+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to locate and inspect the model-selection-routing skill in the Hermes configuration. The default skills directory exists with models.yaml, SKILL.md, references, and scripts subdirectories, while the develop profile equivalent is missing. router.py was found in the scripts directory.

## Facts
- Default skill path: ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/ exists
- Default skill contains: models.yaml, SKILL.md, references/, scripts/
- Develop profile skill path (~/.hermes/profiles/develop/skills/...) does not exist
- router.py located at ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py

## Concepts
- Hermes skills directory structure
- model selection routing
- router.py script

## Files
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 4 · Confidence: 1_
