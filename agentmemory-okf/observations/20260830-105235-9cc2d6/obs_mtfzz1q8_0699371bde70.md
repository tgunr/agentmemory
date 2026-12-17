---
type: FileRead
title: Inspect Hermes home resolution logic
description: Examining hermes_constants.py for directory path logic
resource: agentmemory://observation/obs_mtfzz1q8_0699371bde70
tags: ["path resolution", "environment variables", "platform-specific defaults", "context-local storage", "fileread"]
timestamp: 2026-08-30T16:01:52.251226+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The user inspected the implementation of Hermes home directory resolution. The code distinguishes between context-local overrides and process-level environment variables/platform defaults.

## Facts
- get_hermes_home_override() returns a context-local override if set.
- _get_platform_default_hermes_home() uses %LOCALAPPDATA%\hermes on Windows and ~/.hermes on others.
- _hermes_home_from_env() reads HERMES_HOME env var or falls back to platform default, ignoring context-local overrides.

## Concepts
- path resolution
- environment variables
- platform-specific defaults
- context-local storage

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
