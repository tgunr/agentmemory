---
type: discovery
title: Viewed the 'classify' skill definition
description: Hermes skill for prompting-based MCP server suggestion (port of Kilo /classify)
resource: agentmemory://observation/obs_mtf9e0w9_33d39ec19c0c
tags: ["MCP server classification", "on-device FM router", "SUGGEST-only pattern", "token reduction", "Hermes agent skills", "Kilo port", "discovery"]
timestamp: 2026-08-30T03:37:41.381645+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The classify skill was inspected to understand how it routes prompts through an on-device FM classifier and suggests minimal MCP server sets. It is a suggest-only gate that requires explicit user approval before flipping enabled flags in config.yaml, with a dry-run step before applying changes.

## Facts
- Skill name: classify; version 1.0.0; author: Hermes Agent (ported from Kilo /classify); license: MIT
- Purpose: classify a prompt with the on-device FM router (fm_router binary from Kilo install) and suggest a minimal set of MCP servers to enable to cut token usage
- SUGGEST-only rule: never edits config.yaml on its own; shows suggestion and asks user to accept/decline/modify before applying
- Classifier script: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "<prompt>"; prints label, confidence, and suggested server set
- Apply script: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py --enable <servers> --dry-run first, then --apply; flips only enabled: flag under mcp_servers:, preserves secrets/command/args/comments
- After writing, reload MCP via 'hermes mcp reload' or toggle MCP off/on in settings
- Label→server map includes: redmine, git, desktop-commander (+ macos-community), brave-search, basic-memory (+ docmost), context7, sequential-thinking, apple (+ apple-mcp, iMCP), none (all disabled)
- If confidence < 0.80, append warning: 'Low confidence — consider enabling all servers instead.'
- Original Kilo command lives at ~/.config/kilo/command/classify.md

## Concepts
- MCP server classification
- on-device FM router
- SUGGEST-only pattern
- token reduction
- Hermes agent skills
- Kilo port

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.config/kilo/command/classify.md`
- `config.yaml`

_Importance: 4 · Confidence: 1_
