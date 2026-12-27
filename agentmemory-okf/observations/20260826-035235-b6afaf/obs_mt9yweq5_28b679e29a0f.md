---
type: Search
title: Found quick_commands references across hermes_cli modules
description: grep search for quick_commands in /Users/davec/.hermes/hermes-agent/hermes_cli/*.py
resource: agentmemory://observation/obs_mt9yweq5_28b679e29a0f
tags: ["quick_commands configuration", "terminal shell sanitization", "config defaults schema", "search"]
timestamp: 2026-08-26T10:45:12.458524+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A grep search located quick_commands references in four locations across bang_shell.py, config_defaults.py, and config.py, showing it is both a configurable schema entry and a terminal execution sanitizer pattern.

## Facts
- bang_shell.py:133 references quick_commands sanitizer reuse with local terminal backend
- bang_shell.py:172 notes shell=True is intentional and matches quick_commands
- config_defaults.py:2462 defines "quick_commands": {} default config
- config.py:5172 references "quick_commands" in config schema

## Concepts
- quick_commands configuration
- terminal shell sanitization
- config defaults schema

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
