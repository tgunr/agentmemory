---
type: discovery
title: classify skill: suggest MCP servers for token reduction
description: skill_view returned definition for the classify skill
resource: agentmemory://observation/obs_my3rvsk8_36b8a7960e27
tags: ["MCP server suggestion", "on-device FM router", "token reduction", "SUGGEST-only config change", "discovery"]
timestamp: 2026-12-26T02:00:41.048848+00:00
source: agentmemory
session_id: local-e89daacb460fdf808e4e49a09a497d7cc8e945647aba607f8bfad90f568128c8
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition for the classify skill, which classifies user prompts using an on-device FM router and suggests which MCP servers to enable to reduce token usage. It is suggest-only and requires explicit user acceptance via /apply before any config changes are made. The skill is a Hermes port of Kilo's /classify command and reuses the fm_router binary.

## Facts
- Skill name: classify, version 1.0.0, author Hermes Agent (ported from Kilo /classify), license MIT
- Purpose: classify prompts with on-device FM and suggest minimal MCP server set to cut token usage; SUGGEST-only, applies after user accepts via /apply
- Uses fm_router binary from Kilo install; if missing, user must install Kilo
- Classifier script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py, run with /usr/bin/python3 explicitly
- Applier script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py with --enable and --dry-run/--apply flags
- Saves suggestion to ~/.hermes/.optimize_last.json; model_actionable is false so /apply won't switch models
- Hard rule: never edits config.yaml on its own; /apply preview via /apply-show, --apply rewrites LIVE config.yaml
- --enable is the only toggle flag; named servers become enabled:true, all others false; no --disable flag

## Concepts
- MCP server suggestion
- on-device FM router
- token reduction
- SUGGEST-only config change

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`

_Importance: 5 · Confidence: 1_
