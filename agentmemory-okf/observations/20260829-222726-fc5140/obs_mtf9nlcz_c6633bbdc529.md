---
type: FileRead
title: Read apply_classify.py script
description: Examining the logic for applying MCP server configuration changes
resource: agentmemory://observation/obs_mtf9nlcz_c6633bbdc529
tags: ["idempotency", "MCP servers", "YAML configuration management", "dry-run pattern", "fileread"]
timestamp: 2026-08-30T03:45:07.807730+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The user is inspecting `apply_classify.py`, which is a utility meant to be executed by the agent to apply configuration changes to MCP servers. The script is specifically written to avoid destructive YAML rewrites to preserve user comments and formatting.

## Facts
- The script flips the `enabled` flag for MCP servers in `config.yaml` based on /classify suggestions.
- It uses `HERMES_HOME` environment variable to locate the active profile's config, falling back to `~/.hermes/config.yaml`.
- It is designed to be idempotent and includes a dry-run mode by default.
- The implementation avoids a full `yaml.safe_dump` to preserve comments and structure, opting for line-based manipulation instead.
- A missing `enabled` key in the config is treated as `enabled: true` by default.

## Concepts
- idempotency
- MCP servers
- YAML configuration management
- dry-run pattern

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
