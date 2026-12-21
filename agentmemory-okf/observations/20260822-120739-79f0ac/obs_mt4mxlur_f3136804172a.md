---
type: CommandRun
title: grep config references in optimize.py
description: Searched HERMES_HOME, config.yaml, apply_classify usage in classify scripts
resource: agentmemory://observation/obs_mt4mxlur_f3136804172a
tags: ["configuration management", "MCP toggle", "environment variables", "YAML config", "commandrun"]
timestamp: 2026-08-22T17:11:22.079991+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 4
confidence: 1
---
# Summary

Grep output shows optimize.py orchestrates config changes through apply_classify.py, reads config.yaml from HERMES_HOME (default ~/.hermes), and validates providers against config.yaml's providers block before applying MCP toggles or model switches.

## Facts
- File: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- APPLY_SCRIPT = SKILL_DIR / "apply_classify.py" (line 46)
- HERMES_HOME env var defaults to ~/.hermes; config.yaml path = home + "/config.yaml" (lines 61-62)
- MCP toggle flips mcp_servers enabled flags via apply_classify.py (line 10)
- Provider must exist in config.yaml's providers: block for model switch to apply (lines 56, 155)
- Command ran in cwd /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts, exit code 0

## Concepts
- configuration management
- MCP toggle
- environment variables
- YAML config

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
