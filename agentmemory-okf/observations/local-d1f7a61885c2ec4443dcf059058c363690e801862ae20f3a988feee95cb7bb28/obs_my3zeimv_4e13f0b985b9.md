---
type: discovery
title: Viewed classify skill definition for MCP server suggestion
description: skill_view returned content for the "classify" skill (Hermes port of Kilo /classify)
resource: agentmemory://observation/obs_my3zeimv_4e13f0b985b9
tags: ["MCP server classification", "on-device FM router", "suggest-only configuration", "Kilo /classify port", "discovery"]
timestamp: 2026-12-26T05:31:11.959551+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 5
confidence: 1
---
# Summary

A skill_view call returned the full definition of the "classify" skill, a Hermes port of Kilo's /classify command. It classifies user prompts with an on-device FM router and suggests which MCP servers to enable to reduce token usage, but only as a suggestion that the user must explicitly accept via /apply. The skill saves its output to ~/.hermes/.optimize_last.json and relies on the fm_router binary from a Kilo installation.

## Facts
- Tool: skill_view, skill name: classify, status: ok, duration: 63ms
- Skill classifies prompts with on-device FM router (fm_router binary from Kilo) and suggests a minimal MCP server set
- SUGGEST-only: never edits config.yaml automatically; user must accept via /apply (preview with /apply-show)
- Saves prompt + suggested servers to ~/.hermes/.optimize_last.json for /apply consumption
- Uses /usr/bin/python3 explicitly because bare python3 resolves to Hermes toolchain without PyYAML
- MCP-only: model_actionable is false, so /apply will not switch models
- apply_classify.py uses --enable as the only toggle flag (no --disable); always dry-run before --apply which rewrites live config.yaml
- Classifier script path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py

## Concepts
- MCP server classification
- on-device FM router
- suggest-only configuration
- Kilo /classify port

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`

_Importance: 5 · Confidence: 1_
