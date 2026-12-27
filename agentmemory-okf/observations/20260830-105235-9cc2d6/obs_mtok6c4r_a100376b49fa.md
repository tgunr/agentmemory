---
type: discovery
title: /classify slash command setup discovered in Hermes skills
description: Inspected config.yaml references and classify SKILL.md for MCP server classification skill
resource: agentmemory://observation/obs_mtok6c4r_a100376b49fa
tags: ["slash command", "MCP server classification", "on-device FM classifier", "token reduction", "SUGGEST-only pattern", "Hermes port of Kilo", "クラシファイ slash コマンド", "discovery"]
timestamp: 2026-09-05T15:49:34.055265+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the /classify slash command configuration, revealing it is a Hermes port of Kilo's /classify that uses an on-device FM classifier to suggest which MCP servers to enable for token reduction. The skill follows a strict suggest-only pattern requiring user acceptance before any config changes, and references classify.py and optimize.py scripts in ~/.hermes/config.yaml.

## Facts
- /classify is a Hermes port of the Kilo slash command that classifies prompts with an on-device FM router and suggests minimal MCP server sets to cut token usage
- Skill directory: ~/.hermes/skills/autonomous-ai-agents/classify/ with SKILL.md (version 1.0.0, MIT license)
- config.yaml lines 655, 659, 741, 747 reference classify.py and optimize.py scripts in the skill directory
- The skill is SUGGEST-ONLY — never edits config.yaml on its own; requires explicit user "yes" or "modify" before applying server toggles
- Classifier binary fm_router lives in the Kilo install and is reused as-is; if missing, script errors clearly telling user Kilo must be installed
- There are 18 MCP servers total; apply script flips only the enabled: flag under mcp_servers: and preserves every other key
- Scripts: classify.py (runs classification, prints label/confidence/suggested server set) and optimize.py (applies changes)

## Concepts
- slash command
- MCP server classification
- on-device FM classifier
- token reduction
- SUGGEST-only pattern
- Hermes port of Kilo
- クラシファイ slash コマンド

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
