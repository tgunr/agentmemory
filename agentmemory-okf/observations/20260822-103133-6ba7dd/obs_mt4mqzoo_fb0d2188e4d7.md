---
type: FileRead
title: Read apply_classify.py for MCP enabled-flag editing
description: Agent-facing script that safely applies /classify suggestions by editing config.yaml
resource: agentmemory://observation/obs_mt4mqzoo_fb0d2188e4d7
tags: ["MCP servers", "YAML configuration editing", "dry-run and apply modes", "idempotent script", "agent approval gate", "fileread"]
timestamp: 2026-08-22T17:06:13.408664+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 3
confidence: 1
---
# Summary

A read of the apply_classify.py script shows a safe helper for toggling MCP server enablement in the Hermes config after explicit user approval. Its design prioritizes preserving the rest of the YAML structure and avoiding accidental changes.

## Facts
- Script path is /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py.
- It flips only the enabled key under mcp_servers in ~/.hermes/config.yaml and preserves other keys including command, args, env, and secrets.
- It is idempotent, dry-runs by default, and requires --apply to write changes; usage includes --enable redmine --dry-run and --enable apple-mcp iMCP --apply.
- It validates requested server names against config and errors if mcp_servers is not a mapping or a requested server is missing.
- Writing uses line-based edits inside the mcp_servers block to preserve comments and key order, unlike a full YAML dump.
- The script must be run only after the user explicitly accepts a /classify suggestion; it is never invoked automatically.

## Concepts
- MCP servers
- YAML configuration editing
- dry-run and apply modes
- idempotent script
- agent approval gate

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 3 · Confidence: 1_
