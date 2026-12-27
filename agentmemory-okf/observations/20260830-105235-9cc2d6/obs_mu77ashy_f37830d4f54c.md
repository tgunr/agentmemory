---
type: Observation
title: classify skill definition retrieved via skill_view
description: Tool returned full skill content for the classify MCP-suggestion skill
resource: agentmemory://observation/obs_mu77ashy_f37830d4f54c
tags: ["MCP server classification", "on-device FM router", "token reduction", "SUGGEST-only config changes", "Kilo port", "classify skill", "observation"]
timestamp: 2026-09-18T16:56:44.228162+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The classify skill was viewed through skill_view, revealing a token-reduction workflow that routes user prompts through an on-device FM classifier and suggests which MCP servers to enable. It is strictly suggest-only, requiring explicit user approval before any config.yaml changes, and relies on the Kilo-installed fm_router binary.

## Facts
- Skill name: classify; version 1.0.0; author: Hermes Agent (ported from Kilo /classify); license: MIT
- Purpose: Classify a prompt with the on-device FM router (fm_router binary from Kilo) and suggest a minimal MCP server set to cut token usage
- Hard rule: SUGGEST-only — never edits config.yaml without explicit user acceptance (yes/modify gate)
- Classifier script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py; prints label, confidence, and suggested server set
- Apply script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py; flips only enabled: under mcp_servers:, preserves other keys and comments; dry-run before apply
- If fm_router is missing, user must install Kilo; script errors clearly
- Confidence threshold: if confidence < 0.80, append warning: "Low confidence — consider enabling all servers instead."
- Label-to-server map includes: redmine, git, desktop-commander+macos-community, brave-search, basic-memory+docmost, context7, sequential-thinking, apple-mcp+iMCP, none (all disabled)
- Reference source: ~/.config/kilo/command/classify.md

## Concepts
- MCP server classification
- on-device FM router
- token reduction
- SUGGEST-only config changes
- Kilo port
- classify skill

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.config/kilo/command/classify.md`

_Importance: 5 · Confidence: 1_
