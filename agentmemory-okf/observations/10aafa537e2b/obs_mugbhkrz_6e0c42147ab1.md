---
type: FileRead
title: Read hermes_constants.py shared constants
description: First 50 lines of 1648-line file showing ContextVar home override and indicator styles
resource: agentmemory://observation/obs_mugbhkrz_6e0c42147ab1
tags: ["Python ContextVar", "shared constants module", "TUI indicator styles", "Hermes Agent configuration", "context-local override", "fileread"]
timestamp: 2026-09-25T02:03:54.860733+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read the first 50 lines of hermes_constants.py, a 1648-line shared constants module for Hermes Agent. The file defines context-local Hermes home override via ContextVar, TUI busy-indicator styles kept in sync with a TypeScript frontend, and imports container detection utilities. Content was truncated, requiring offset=51 to continue reading.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Total lines: 1648, file size: 73638 bytes, truncated at line 50
- Defines INDICATOR_STYLES tuple ("ascii", "emoji", "kaomoji", "unicode") synced with ui-tui/src/app/interfaces.ts
- DEFAULT_INDICATOR_STYLE is "kaomoji"
- Uses ContextVar _HERMES_HOME_OVERRIDE for context-local Hermes home override without mutating os.environ
- Import-safe, stdlib-only module with no circular-import risk
- Imports from hermes_platform.host.runtime: _detect_container, is_container, is_termux, is_wsl

## Concepts
- Python ContextVar
- shared constants module
- TUI indicator styles
- Hermes Agent configuration
- context-local override

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
