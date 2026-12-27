---
type: FileRead
title: Read config.py showing write_platform_config_field and TERMINAL_CONFIG_ENV_MAP
description: Lines 3610-3659 of 6226 in hermes_cli/config.py
resource: agentmemory://observation/obs_mtk33ni2_64a127e7fc33
tags: ["platform config persistence", "environment variable mapping", "raw config vs loaded config", "fileread"]
timestamp: 2026-09-02T12:40:30.647600+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 4
confidence: 1
---
# Summary

Read a section of hermes_cli/config.py revealing a function that writes scalar platform configuration fields and the beginning of a terminal environment variable mapping. The function supports both loaded-config and raw-config write paths, relevant for CLI setup flows versus dashboard routes. File is large (6226 lines) and the read was truncated, indicating more content follows.

## Facts
- Function write_platform_config_field persists scalar fields under config["platforms"][platform_key][field_key]
- Supports raw=True to write directly to raw config file instead of loaded config
- TERMINAL_CONFIG_ENV_MAP maps config keys to environment variables starting at line 3638
- File is 6226 lines total, 261536 bytes, read was truncated at offset 3660

## Concepts
- platform config persistence
- environment variable mapping
- raw config vs loaded config

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
