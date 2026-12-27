---
type: FileRead
title: Viewed "classify" skill definition
description: Skill for classifying prompts and suggesting MCP servers to reduce token usage
resource: agentmemory://observation/obs_my0k4xm8_d7d9d4aa482a
tags: ["MCP server optimization", "token reduction", "on-device FM classifier", "suggest-only skill", "fileread"]
timestamp: 2026-12-23T20:00:32.048854+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full "classify" skill content. This Hermes skill ports Kilo's /classify command: it runs the on-device FM router to label a prompt and suggests a minimal set of MCP servers, saving the suggestion to .optimize_last.json without modifying config. Application happens only through explicit /apply, with dry-run-first via apply_classify.py.

## Facts
- Skill name: classify, version 1.0.0, author: Hermes Agent (ported from Kilo /classify), license: MIT
- Classifies a prompt with the on-device FM router (fm_router binary from Kilo install) and maps the label to a minimal MCP server set
- Hard rule: SUGGEST ONLY — never edits config.yaml on its own; saves suggestion to ~/.hermes/.optimize_last.json
- User accepts via /apply (preview with /apply-show); modify path uses apply_classify.py with --enable flag only (no --disable)
- Classifier script path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py; apply script: apply_classify.py in same dir
- Must use /usr/bin/python3 explicitly (bare python3 resolves to Hermes toolchain lacking PyYAML)
- MCP-only: model_actionable is false, so /apply will not switch models

## Concepts
- MCP server optimization
- token reduction
- on-device FM classifier
- suggest-only skill

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
