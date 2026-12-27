---
type: FileRead
title: Viewed "classify" skill definition
description: Skill that classifies prompts with on-device FM router and suggests MCP servers
resource: agentmemory://observation/obs_mtf4o4wi_321401e362ca
tags: ["MCP server management", "on-device FM router classification", "token reduction", "config.yaml editing", "fileread"]
timestamp: 2026-08-30T01:25:35.051377+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The classify skill was loaded via skill_view. It defines a workflow for classifying a user prompt with an on-device FM router (fm_router from Kilo), mapping the resulting label to a minimal set of MCP servers, and suggesting (not auto-applying) that set. Application requires explicit user acceptance and uses a bundled apply script that only flips enabled: flags while preserving other keys and comments.

## Facts
- Skill "classify" is a Hermes port of Kilo /classify command, version 1.0.0, MIT license
- Uses on-device FM router binary (fm_router) from Kilo install to classify prompt into a label
- Classifier script at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py
- Apply script at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py supports --dry-run and --apply
- Hard rule: SUGGEST ONLY — never edits config.yaml without explicit user acceptance
- Label-to-server map: redmine→redmine, git→git, desktop-commander→desktop-commander+macos-community, brave-search→brave-search, basic-memory→basic-memory+docmost, context7→context7, sequential-thinking→sequential-thinking, apple→apple-mcp+iMCP, none→all disabled
- If confidence < 0.80, append low-confidence warning suggesting all servers
- After applying, reload MCP via "hermes mcp reload"

## Concepts
- MCP server management
- on-device FM router classification
- token reduction
- config.yaml editing

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
