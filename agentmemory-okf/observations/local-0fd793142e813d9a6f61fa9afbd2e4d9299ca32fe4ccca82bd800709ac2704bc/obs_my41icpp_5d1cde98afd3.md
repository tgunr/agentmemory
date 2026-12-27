---
type: discovery
title: Viewed classify skill definition for MCP server suggestion
description: skill_view tool returned the full "classify" skill documentation
resource: agentmemory://observation/obs_my41icpp_5d1cde98afd3
tags: ["MCP server suggestion", "on-device FM router", "classify skill", "SUGGEST-only", "/apply", "apply_classify.py", "discovery"]
timestamp: 2026-12-26T06:30:10.141835+00:00
source: agentmemory
session_id: local-0fd793142e813d9a6f61fa9afbd2e4d9299ca32fe4ccca82bd800709ac2704bc
importance: 5
confidence: 1
---
# Summary

The agent retrieved the full definition of the "classify" skill via skill_view. The skill classifies user prompts with the on-device FM router and suggests a minimal set of MCP servers to enable, but it is strictly suggest-only and requires explicit user acceptance via /apply before any live config changes. It reuses Kilo's fm_router binary, stores suggestions in ~/.hermes/.optimize_last.json, and its apply script rewrites config.yaml only after a dry-run.

## Facts
- skill_view returned the "classify" skill (version 1.0.0, author Hermes Agent, ported from Kilo /classify)
- Skill classifies prompts using on-device FM router (fm_router binary from Kilo install) and suggests a minimal MCP server set
- Hard rule: SUGGEST only — never edits config.yaml on its own; saves to ~/.hermes/.optimize_last.json
- User accepts via /apply (preview with /apply-show); model_actionable is false so /apply won't switch models
- Classifier script at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py; apply script at apply_classify.py
- Must invoke /usr/bin/python3 explicitly — bare python3 resolves to Hermes toolchain without PyYAML
- apply_classify.py --enable toggles named servers on and all others off; --apply rewrites LIVE config.yaml, dry-run first required

## Concepts
- MCP server suggestion
- on-device FM router
- classify skill
- SUGGEST-only
- /apply
- apply_classify.py

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`
- `~/.config/kilo/command/classify.md`

_Importance: 5 · Confidence: 1_
