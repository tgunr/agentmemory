---
type: FileRead
title: Read apply_classify.py lines 42-121
description: Hermes autonomous-ai-agents classify script for toggling MCP servers
resource: agentmemory://observation/obs_mtf45mcp_95fae686a021
tags: ["MCP server configuration", "dry-run pattern", "YAML config preservation", "autonomous-ai-agents classify", "fileread"]
timestamp: 2026-08-30T01:11:11.204853+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 2
confidence: 1
---
# Summary

Read the apply function in apply_classify.py which toggles MCP server enabled flags in config.yaml based on a classification suggestion. The function supports dry-run validation and preserves config file structure/comments during writes by manipulating lines directly rather than using a full YAML dump.

## Facts
- Function apply(enabled_set: set[str], dry_run: bool) -> int flips enabled flags in config.yaml
- Validates all requested servers exist in config.mcp_servers before making changes
- Dry-run mode prints planned changes without writing; --apply writes config.yaml
- Writes config line-by-line preserving comments and structure instead of yaml.safe_dump
- Returns 0 on success, 1 on error (missing servers, non-mapping config, no enabled lines found)
- File has 139 total lines; this read covered lines 42-121, truncated, hint: use offset=122
- Instructs user to run "hermes mcp reload" or toggle MCP off/on after writing changes

## Concepts
- MCP server configuration
- dry-run pattern
- YAML config preservation
- autonomous-ai-agents classify

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 2 · Confidence: 1_
