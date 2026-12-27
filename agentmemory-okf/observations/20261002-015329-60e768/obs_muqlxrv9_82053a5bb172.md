---
type: FileRead
title: apply_classify.py references config.yaml and yaml usage
description: Script flips mcp_servers enabled flags in Hermes config.yaml
resource: agentmemory://observation/obs_muqlxrv9_82053a5bb172
tags: ["config.yaml", "yaml", "mcp_servers", "fileread"]
timestamp: 2026-10-02T06:54:08.467326+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Searched for "yaml" in apply_classify.py, revealing how the classify skill applies suggestions by toggling mcp_servers enabled flags in config.yaml, resolving the target via get_hermes_home() with optional --config override, and preserving file structure on write.

## Facts
- File: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Dry-run by default; --apply writes config.yaml
- Hermes core loads single file: get_hermes_home() / "config.yaml"
- Supports --config PATH override
- Imports yaml module; uses yaml.safe_load for reading
- Write-back preserves structure rather than full yaml.safe_dump

## Concepts
- config.yaml
- yaml
- mcp_servers

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
