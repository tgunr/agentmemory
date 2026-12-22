---
type: Observation
title: classify skill documentation retrieved via skill_view
description: Tool result for skill_view with name "classify"
resource: agentmemory://observation/obs_mxydyftp_22c085823e92
tags: ["MCP server suggestion", "on-device FM classification", "token reduction", "SUGGEST-only workflow", "config.yaml management", "observation"]
timestamp: 2026-12-22T07:31:59.005964+00:00
source: agentmemory
session_id: local-c7fd17dfa7140096fa8dd9a1bb66cedae0b9e969c9f66aaa7669ec2d066f709a
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned documentation for the "classify" skill, which classifies user prompts using an on-device foundation model router and suggests a minimal set of MCP servers to enable for token reduction. The skill is suggest-only and requires explicit user acceptance via /apply before any configuration changes. It relies on Kilo's fm_router binary and Python scripts that must be run with /usr/bin/python3 because the Hermes toolchain lacks PyYAML.

## Facts
- Skill name: classify; version: 1.0.0; author: Hermes Agent; license: MIT
- Classifies a prompt with the on-device FM router (fm_router from Kilo) and suggests a minimal MCP server set to cut token usage
- SUGGEST-only: never edits config.yaml on its own; saves prompt + servers to ~/.hermes/.optimize_last.json
- User accepts via /apply (preview with /apply-show); /apply runs optimize.py --apply-last for MCP toggles only
- Must use /usr/bin/python3 explicitly — bare python3 resolves to Hermes toolchain without PyYAML and breaks apply_classify.py
- Scripts located at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py and apply_classify.py
- apply_classify.py --enable enables named servers and sets all others to false; no --disable flag exists
- Always dry-run before --apply because --apply rewrites the LIVE config.yaml
- Model is not switched: model_actionable is false for classify saves
- Port of Kilo /classify command (~/.config/kilo/command/classify.md); Kilo must be installed for fm_router

## Concepts
- MCP server suggestion
- on-device FM classification
- token reduction
- SUGGEST-only workflow
- config.yaml management

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`
- `~/.config/kilo/command/classify.md`

_Importance: 5 · Confidence: 1_
