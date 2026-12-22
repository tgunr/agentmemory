---
type: FileRead
title: Read optimize.py lines 300-379
description: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_muuwrwm0_4245411b15d4
tags: ["MCP server configuration", "model/provider routing", "classify suggestion", "Python CLI argument parsing", "fileread"]
timestamp: 2026-10-05T07:08:35.155555+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Read the middle section of optimize.py, which implements the core optimization flow: parsing arguments, running classify and route to produce MCP server and model/provider suggestions, checking provider configurability, persisting the suggestion for later re-application, and deciding between apply, dry-run, or interactive choice based on flags and TTY availability.

## Facts
- File path: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Total lines: 393; file size: 15930 bytes; read shows lines 300-379 (truncated, offset=380 to continue)
- CLI args handled: --enable (nargs=*), --list, --yes, --last, --apply-last, --apply
- Calls run_classify(prompt) for MCP server label/confidence/servers and run_route(prompt) for model/provider route
- model_actionable is True only when route provider and model are set and provider is in _configured_providers()
- Saves prompt + suggestion via _save() so it can be re-applied later with --apply-last or --apply
- In non-TTY mode prints dry-run message; in TTY mode calls _interactive_choice()

## Concepts
- MCP server configuration
- model/provider routing
- classify suggestion
- Python CLI argument parsing

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
