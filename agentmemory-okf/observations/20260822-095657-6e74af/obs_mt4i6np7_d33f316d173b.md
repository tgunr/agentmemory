---
type: CommandRun
title: Discovery of optimize and classify skills
description: Searching for skill directories and configuration mappings
resource: agentmemory://observation/obs_mt4i6np7_d33f316d173b
tags: ["skill discovery", "agent configuration", "python scripts", "autonomous-ai-agents", "commandrun"]
timestamp: 2026-08-22T14:58:26.296261+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

The user searched for skills related to optimization and classification within the Hermes environment. The search identified the physical locations of the skill scripts and their corresponding command definitions in the global configuration file.

## Facts
- Skill directories found at ~/.hermes/skills/autonomous-ai-agents/optimize and ~/.hermes/skills/autonomous-ai-agents/classify
- Default config ~/.hermes/config.yaml maps 'classify' to python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
- Default config ~/.hermes/config.yaml maps 'optimize' to python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Default config ~/.hermes/config.yaml maps 'action' to python3 ~/.hermes/scripts/action.py

## Concepts
- skill discovery
- agent configuration
- python scripts
- autonomous-ai-agents

## Files
- `~/.hermes/skills/autonomous-ai-agents/optimize`
- `~/.hermes/skills/autonomous-ai-agents/classify`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
