---
type: Search
title: Viewed "classify" skill definition
description: skill_view retrieved the classify skill used to suggest MCP servers via on-device FM
resource: agentmemory://observation/obs_mu6vsr3i_012a1af4f738
tags: ["MCP server classification", "on-device FM router", "suggest-only gating", "token reduction", "search"]
timestamp: 2026-09-18T11:34:46.825844+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The agent viewed the "classify" skill definition, which classifies a user prompt using an on-device FM router (fm_router from Kilo) and suggests a minimal set of MCP servers to enable to reduce token usage. The skill is strictly suggest-only and requires explicit user acceptance (yes/no/modify) before any config changes are made.

## Facts
- Skill name: classify, version 1.0.0, author Hermes Agent (ported from Kilo /classify), license MIT
- SUGGEST-only: never edits config.yaml on its own; requires explicit user acceptance before applying
- Uses fm_router binary from Kilo install via ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
- Apply script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py with --enable/--apply/--dry-run flags
- Label→server map includes redmine, git, desktop-commander (+macos-community), brave-search, basic-memory (+docmost), context7, sequential-thinking, apple (+apple-mcp, iMCP), none (all disabled)
- Confidence threshold 0.80; below it appends "Low confidence — consider enabling all servers instead"
- Kilo source: ~/.config/kilo/command/classify.md; MCP reload via "hermes mcp reload" after applying

## Concepts
- MCP server classification
- on-device FM router
- suggest-only gating
- token reduction

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.config/kilo/command/classify.md`

_Importance: 5 · Confidence: 1_
