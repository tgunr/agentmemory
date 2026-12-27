---
type: discovery
title: Viewed optimize skill definition
description: skill_view(name="optimize") returned the full SKILL.md content
resource: agentmemory://observation/obs_mtf93jie_19eff46db62e
tags: ["model routing", "MCP classification", "skill system", "prompt optimization", "discovery"]
timestamp: 2026-08-30T03:29:32.290923+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete definition for the optimize skill, which unifies model provider selection and MCP server classification into a single suggestion. The skill runs two engines, presents a unified suggestion to the user, and only writes live config (MCP flags in config.yaml) or emits a /model command after explicit user acceptance via --apply.

## Facts
- Skill name: optimize, version 1.0.0, author Hermes Agent, license MIT
- Path: autonomous-ai-agents/optimize/SKILL.md; skill dir: /Users/davec/.hermes/skills/autonomous-ai-agents/optimize
- Combines model routing (model-selection-routing/scripts/router.py) and MCP classification (classify/scripts/classify.py) in one pass
- Entry script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Dry-run by default; --apply writes MCP enabled flags in config.yaml and prints /model <provider/model> command
- User accept gate required (yes/no/modify) before applying changes
- Related commands: /classify (MCP only), /route (model only), /optimize (both)
- Reference: references/dispatch.md covers /optimize surfacing and redundant-skill-removal incident history

## Concepts
- model routing
- MCP classification
- skill system
- prompt optimization

## Files
- `autonomous-ai-agents/optimize/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `model-selection-routing/scripts/router.py`
- `classify/scripts/classify.py`
- `classify/scripts/apply_classify.py`
- `references/dispatch.md`

_Importance: 5 · Confidence: 1_
