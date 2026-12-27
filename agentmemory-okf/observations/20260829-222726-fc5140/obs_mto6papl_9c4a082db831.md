---
type: discovery
title: Optimize skill: combined model + MCP router specification
description: skill_view for autonomous-ai-agents/optimize
resource: agentmemory://observation/obs_mto6papl_9c4a082db831
tags: ["model routing", "MCP classification", "Hermes skills", "config path resolution", "permanent servers", "discovery"]
timestamp: 2026-09-05T09:32:24.053181+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

The skill_view returned the full specification for the optimize skill, which unifies model routing (router.py) and MCP classification (classify.py) into a single suggestion. It details state persistence to .optimize_last.json, apply gating, the agentmemory permanence rule, and config-path resolution via Hermes core conventions rather than profile-first paths.

## Facts
- Skill name: optimize (autonomous-ai-agents/optimize), version 1.0.0, author Hermes Agent, MIT license
- Description: Combined prompt router + MCP classifier that suggests the right model AND right MCP servers in one pass, applying both on accept
- Entry script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "<prompt>"
- Saves suggestion to get_hermes_home()/.optimize_last.json, NOT profiles/<active>/
- Interactive shell asks apply/modify/reject; non-interactive prints+saves, re-apply via --apply-last
- agentmemory is the ONLY permanent server, enforced via PERMANENT_SERVERS = {"agentmemory"} in apply_classify.py
- Config path resolved as get_hermes_home() / "config.yaml", mirroring hermes_cli.config.get_config_path; do NOT hardcode profiles/default/config.yaml
- get_hermes_home() provided import-safely by classify/scripts/_hermes_home.py (uses hermes_constants when importable)

## Concepts
- model routing
- MCP classification
- Hermes skills
- config path resolution
- permanent servers

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `model-selection-routing/scripts/router.py`
- `classify/scripts/classify.py`
- `classify/scripts/_hermes_home.py`

_Importance: 6 · Confidence: 1_
