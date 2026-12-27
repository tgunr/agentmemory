---
type: FileRead
title: Read apply_classify.py script for toggling MCP server enabled flags
description: Hermes autonomous-ai-agents skill script
resource: agentmemory://observation/obs_mtf9axu6_bb4f8aeab6ec
tags: ["MCP server configuration", "YAML config editing", "Hermes profile", "dry-run pattern", "idempotent config mutation", "fileread"]
timestamp: 2026-08-30T03:35:17.449553+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The agent read apply_classify.py, a Python script that applies /classify suggestions by flipping `enabled` flags under `mcp_servers` in the active Hermes profile's config.yaml. It safely preserves all other config structure and comments via line-level text editing rather than full YAML serialization, defaults to dry-run mode, and is only invoked after explicit user acceptance of a classify suggestion.

## Facts
- Script path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Flips only the `enabled` key under `mcp_servers:` in config.yaml; preserves all other keys untouched
- Dry-run by default; requires --apply to write config.yaml
- Resolves config path via HERMES_HOME env var, falling back to ~/.hermes/config.yaml
- Missing `enabled:` key defaults to True (server enabled)
- Uses line-by-line text editing inside mcp_servers block to preserve comments and structure instead of yaml.safe_dump
- Validates all requested servers exist before making changes
- Idempotent: re-running with same set produces no changes

## Concepts
- MCP server configuration
- YAML config editing
- Hermes profile
- dry-run pattern
- idempotent config mutation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
