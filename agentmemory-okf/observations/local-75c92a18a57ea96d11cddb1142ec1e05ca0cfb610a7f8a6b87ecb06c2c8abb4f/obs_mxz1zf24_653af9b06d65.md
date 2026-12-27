---
type: CommandRun
title: Searched for enabled flag checks in MCP config files
description: grep across hermes_cli/mcp_config.py and tools/mcp/*.py
resource: agentmemory://observation/obs_mxz1zf24_653af9b06d65
tags: ["enabled configuration flag", "MCP config parsing", "bool default True pattern", "commandrun"]
timestamp: 2026-12-22T18:44:35.452944+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A terminal grep command was executed to locate all references to an "enabled" configuration flag across MCP-related Python files. The search found consistent usage patterns where enabled defaults to True when missing, with explicit boolean checks in mcp_config.py, connection.py, events.py, and models.py. This matters for understanding how the enabled flag is parsed and defaulted throughout the MCP configuration system.

## Facts
- Command searched for patterns: get("enabled"), get('enabled'), enabled.*is False, "enabled", True
- hermes_cli/mcp_config.py:580 checks isinstance(raw.get("enabled"), bool)
- hermes_cli/mcp_config.py:668 checks isinstance(existing_entry.get("enabled"), bool)
- hermes_cli/mcp_config.py:672 checks if preserved_enabled is False
- tools/mcp/connection.py:623 and :634 use get("enabled", True) for sampling and elicitation
- tools/mcp/events.py:246, 317, 334 reference get("enabled", True) with default True
- tools/mcp/models.py:281 uses _parse_boolish(cfg.get("enabled", True), default=True)
- Command completed successfully with exit code 0

## Concepts
- enabled configuration flag
- MCP config parsing
- bool default True pattern

## Files
- `hermes_cli/mcp_config.py`
- `tools/mcp/connection.py`
- `tools/mcp/events.py`
- `tools/mcp/models.py`

_Importance: 4 · Confidence: 1_
