---
type: CommandRun
title: Hermes default profile check and dry-run optimize
description: Terminal inspection of HERMES_HOME, enabled MCP servers, and optimize.py dry-run on Abacus prompt
resource: agentmemory://observation/obs_mtf9c0v4_547df11cae14
tags: ["MCP server configuration", "model optimization / classify", "HERMES_HOME environment variable", "dry-run vs apply", "commandrun"]
timestamp: 2026-08-30T03:36:08.028635+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The shell inspected the Hermes default profile configuration and ran optimize.py in dry-run mode against an Abacus data-gathering prompt. HERMES_HOME is unset, the default profile has agentmemory and context7 MCP servers enabled, and the optimizer suggested a kilocode model with all MCP servers disabled, but skipped the model switch because kilocode is not a configured provider.

## Facts
- HERMES_HOME is unset in the current shell
- Default profile config path: ~/.hermes/profiles/default/config.yaml
- Currently enabled MCP servers in default profile: agentmemory, context7
- Dry-run optimize executed on an Abacus prompt targeting default profile and folder /Volumes/AI/Abacus
- Optimize suggestion: task_type=general, tier=2, provider=kilocode, model=kilo-auto/efficient, cost=low
- MCP confidence 0.00; all MCP servers would be disabled; none would be enabled
- Model switch SKIPPED because provider 'kilocode' is not configured in config.yaml providers
- Changes require --apply to write MCP flags; this was suggestion-only

## Concepts
- MCP server configuration
- model optimization / classify
- HERMES_HOME environment variable
- dry-run vs apply

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
