---
type: CommandRun
title: Hermes MCP schema cache missing; lazy installs enabled in config
description: Post-tool-call observation from terminal command execution
resource: agentmemory://observation/obs_mxma5y2j_c5c8e47a6efa
tags: ["MCP schema cache", "Hermes configuration", "lazy installs", "terminal command execution", "commandrun"]
timestamp: 2026-12-13T20:12:36.667669+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to inspect the Hermes MCP schema cache JSON file but the file was not found at /Users/davec/.hermes/mcp_schema_cache.json. The same command grepped ~/.hermes/config.yaml and found allow_lazy_installs set to true on line 1131. The command execution completed successfully despite being flagged for inline script execution and auto-approved.

## Facts
- File /Users/davec/.hermes/mcp_schema_cache.json does not exist (FileNotFoundError)
- ~/.hermes/config.yaml line 1131 contains allow_lazy_installs: true
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval
- Command duration was 317ms with exit code 0 and status ok

## Concepts
- MCP schema cache
- Hermes configuration
- lazy installs
- terminal command execution

## Files
- `/Users/davec/.hermes/mcp_schema_cache.json`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
