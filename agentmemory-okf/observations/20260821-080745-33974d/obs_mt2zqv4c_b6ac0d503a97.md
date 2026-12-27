---
type: discovery
title: Viewed classify skill definition
description: skill_view returned details for the classify skill
resource: agentmemory://observation/obs_mt2zqv4c_b6ac0d503a97
tags: ["classify skill", "MCP server suggestion", "on-device FM router", "token reduction", "SUGGEST-only workflow", "discovery"]
timestamp: 2026-08-21T13:34:30.150428+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The agent retrieved the classify skill definition via skill_view. This skill is a Hermes port of Kilo's /classify command that routes user prompts through an on-device FM classifier and suggests a minimal MCP server set to reduce token usage. It enforces a suggest-only workflow: show the suggestion, ask for yes/no/modify, dry-run, apply only after acceptance, then reload MCP.

## Facts
- Skill name: classify
- Description: Classify a prompt with on-device FM and suggest MCP servers to enable to cut token usage
- SUGGEST-only — never edits config.yaml on its own; applies only after explicit user acceptance
- Version 1.0.0, author Hermes Agent (ported from Kilo /classify), license MIT
- Classifier binary fm_router lives in Kilo install; scripts at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py and apply_classify.py
- Label→server map includes redmine, git, desktop-commander (+macos-community), brave-search, basic-memory (+docmost), context7, sequential-thinking, apple (+apple-mcp, iMCP), none (all disabled)
- If confidence < 0.80, append warning: "Low confidence — consider enabling all servers instead"
- Apply step flips only enabled: flag under mcp_servers, preserves secrets/command/args/comments, always dry-run first, then hermes mcp reload

## Concepts
- classify skill
- MCP server suggestion
- on-device FM router
- token reduction
- SUGGEST-only workflow

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
