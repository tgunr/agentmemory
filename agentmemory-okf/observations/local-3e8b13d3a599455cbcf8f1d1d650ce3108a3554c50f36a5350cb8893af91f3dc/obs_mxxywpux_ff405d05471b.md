---
type: discovery
title: View classify skill definition and apply procedure
description: skill_view returned content for the "classify" skill (v1.0.0)
resource: agentmemory://observation/obs_mxxywpux_ff405d05471b
tags: ["MCP server selection", "on-device FM router", "suggest-only configuration changes", "Hermes skills", "discovery"]
timestamp: 2026-12-22T00:30:44.457966+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 5
confidence: 1
---
# Summary

The agent viewed the "classify" skill definition, a Hermes port of Kilo's /classify command. The skill classifies user prompts using an on-device FM router and suggests which MCP servers to enable to reduce token usage. It operates in suggest-only mode, persisting results to ~/.hermes/.optimize_last.json for user acceptance via /apply, and requires explicit /usr/bin/python3 because bare python3 resolves to the Hermes toolchain lacking PyYAML.

## Facts
- Skill name: classify, version 1.0.0, author: Hermes Agent, license: MIT
- Purpose: classify a prompt with the on-device FM router (fm_router) and suggest a minimal MCP server set to cut token usage
- Hard rule: SUGGEST only — never edits config.yaml on its own; saves prompt + servers to ~/.hermes/.optimize_last.json
- User accepts via /apply (preview with /apply-show); model_actionable is false for classify saves so /apply does not switch models
- Classifier script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py, must run with /usr/bin/python3 explicitly
- Apply script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py, has --enable only (no --disable); --apply rewrites live config.yaml
- Requires fm_router binary from a Kilo install; errors clearly if missing

## Concepts
- MCP server selection
- on-device FM router
- suggest-only configuration changes
- Hermes skills

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`

_Importance: 5 · Confidence: 1_
