---
type: discovery
title: Discovered classify skill for MCP server suggestion
description: skill_view returned details for the "classify" skill
resource: agentmemory://observation/obs_mxycvsod_05fce30449a1
tags: ["MCP server suggestion", "on-device FM router", "classify skill", "SUGGEST-only pattern", "config.yaml management", "classificar con FM en dispositivo", "discovery"]
timestamp: 2026-12-22T07:01:56.077010+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition of the classify skill. It is a SUGGEST-only skill that classifies user prompts via an on-device FM router (fm_router from Kilo) and recommends which MCP servers to enable to cut token usage. It never auto-applies; changes require explicit user acceptance via /apply. The skill emphasizes using /usr/bin/python3 to avoid PyYAML issues in the Hermes toolchain, and apply_classify.py uses an --enable-only toggle model with dry-run/apply separation.

## Facts
- Skill name: classify, version 1.0.0, author Hermes Agent (ported from Kilo /classify), license MIT
- Purpose: Classify prompts with on-device FM router and suggest minimal MCP server set to reduce token usage
- SUGGEST-only: never edits config.yaml automatically; saves to ~/.hermes/.optimize_last.json; user must type /apply to accept
- Classifier binary fm_router lives in Kilo install; reused as-is; if missing, user must install Kilo
- Uses /usr/bin/python3 explicitly, not bare python3, because Hermes toolchain lacks PyYAML
- Scripts located at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py and apply_classify.py
- apply_classify.py --enable flag sets named servers to enabled:true and all others to false; no --disable flag exists
- apply_classify.py supports --dry-run and --apply; --apply rewrites live config.yaml
- MCP-only: model_actionable is false, so /apply will not switch models
- Task ID: cron:4146a8cc1cca:3eb7621715104fc8a9e1326d9027cda6; tool_call_id: call_3641b933c8ffe59432bb36ee; duration 101ms; status ok

## Concepts
- MCP server suggestion
- on-device FM router
- classify skill
- SUGGEST-only pattern
- config.yaml management
- classificar con FM en dispositivo

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`

_Importance: 5 · Confidence: 1_
