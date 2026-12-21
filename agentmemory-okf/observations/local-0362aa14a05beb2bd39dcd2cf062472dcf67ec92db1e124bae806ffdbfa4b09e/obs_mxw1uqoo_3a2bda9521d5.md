---
type: FileRead
title: Read opportunity_scanner/config.py configuration module
description: Tool read_file returned content of the scanner config schema and validation module
resource: agentmemory://observation/obs_mxw1uqoo_3a2bda9521d5
tags: ["configuration schema validation", "YAML/JSON config parsing", "opportunity scanner", "environment variable auth", "fileread"]
timestamp: 2026-12-20T16:17:38.712683+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 4
confidence: 1
---
# Summary

The agent read config.py, which implements the configuration schema, defaults, and validation for a daily opportunity scanner. The module validates YAML/JSON config with global run settings, sources, and topics, reporting all problems together with location hints. This matters because it defines the scanner's core trade topics and authentication pattern via environment variables.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/opportunity_scanner/config.py
- Task ID: 9273a8a5-96c7-40d8-b696-41a70bc0fc68, read succeeded with no error
- Module defines CORE_TOPICS: laser-cutting, cnc, sign-making, cabinetry, automation
- SOURCE_TYPES supported: reddit, web
- DEFAULTS include timezone America/Chicago, run_hour 7, output_dir ./out, max_items_per_source 25, rate_limit_delay_seconds 2.0, dedupe_window_days 30
- ConfigError is raised when config fails validation, with problems prefixed by document location
- Credentials must use auth_env environment variable names, never inline secrets

## Concepts
- configuration schema validation
- YAML/JSON config parsing
- opportunity scanner
- environment variable auth

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/opportunity_scanner/config.py`

_Importance: 4 · Confidence: 1_
