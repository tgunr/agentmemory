---
type: discovery
title: Classify skill: suggest MCP servers for token reduction
description: skill_view for name: classify
resource: agentmemory://observation/obs_mtf44ltk_52ea088686d8
tags: ["MCP server classification", "on-device FM router", "token reduction", "SUGGEST-only gating", "fm_router", "Kilo port", "discovery"]
timestamp: 2026-08-30T01:10:23.859870+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

The agent viewed the classify skill definition, a Hermes port of the Kilo /classify command. It uses an on-device FM router to classify prompts and suggest a minimal MCP server set for token reduction, operating under a strict SUGGEST-only gate that requires user acceptance before any config.yaml changes. The skill references the classify.py and apply_classify.py scripts and maps classifier labels to specific MCP servers.

## Facts
- Skill name: classify, version 1.0.0, author Hermes Agent (ported from Kilo /classify), license MIT
- Classifies prompts with on-device FM router (fm_router binary from Kilo install) and suggests minimal MCP server set to cut token usage
- SUGGEST-only: never edits config.yaml on its own; requires explicit user "yes" or "modify" before applying; "no" leaves all 18 servers enabled
- Classifier script: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "<prompt>" prints label, confidence, and suggested server set
- Apply script: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py --enable <servers> --apply; always dry-run first with --dry-run
- After writing, reload MCP via "hermes mcp reload" or toggle MCP off/on in settings
- Label → server map: redmine, git, desktop-commander (+ macos-community), brave-search, basic-memory (+ docmost), context7, sequential-thinking, apple (apple-mcp, iMCP), none (all disabled)
- If confidence < 0.80, append warning: "Low confidence — consider enabling all servers instead."
- If fm_router is missing, script errors and user must install Kilo

## Concepts
- MCP server classification
- on-device FM router
- token reduction
- SUGGEST-only gating
- fm_router
- Kilo port

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.config/kilo/command/classify.md`

_Importance: 3 · Confidence: 1_
