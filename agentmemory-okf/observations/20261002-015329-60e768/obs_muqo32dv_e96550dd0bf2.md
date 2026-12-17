---
type: discovery
title: Explore optimize skill directory and documentation
description: Inspecting file structure and script usage in the optimize skill
resource: agentmemory://observation/obs_muqo32dv_e96550dd0bf2
tags: ["MCP classification", "skill structure", "python script invocation", "discovery"]
timestamp: 2026-10-02T07:54:14.609166+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The agent investigated the directory structure of the 'optimize' skill to locate executable scripts. It discovered that while the skill is named 'optimize', the actual implementation scripts reside in a sibling 'classify' directory as documented in SKILL.md.

## Facts
- Directory $HOME/.hermes/skills/autonomous-ai-agents/optimize contains SKILL.md and a references directory
- The scripts directory does not exist within the optimize skill directory
- SKILL.md indicates scripts are actually located in a 'classify' subdirectory: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/
- Key scripts identified: optimize.py, classify.py, and apply_classify.py

## Concepts
- MCP classification
- skill structure
- python script invocation

## Files
- `~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
