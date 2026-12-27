---
type: FileRead
title: Read hermes_constants.py (first 30 lines)
description: Shared constants module, stdlib-only, import-safe
resource: agentmemory://observation/obs_mugcrzqs_4173c2f491c6
tags: ["shared constants", "context-local override", "ContextVar", "import-safe module", "fileread"]
timestamp: 2026-09-25T02:40:00.433513+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

Read the top of hermes_constants.py, which defines shared constants and a context-local Hermes home override mechanism. The file is large (1352 lines) and only the first 30 lines were retrieved, so further reads are needed to inspect remaining constants and helpers.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Total lines: 1352; first 30 lines shown (truncated)
- Module is import-safe and stdlib-only, importable anywhere without circular-import risk
- Defines INDICATOR_STYLES = ('ascii', 'emoji', 'kaomoji', 'unicode') and DEFAULT_INDICATOR_STYLE = 'kaomoji'
- Uses ContextVar _HERMES_HOME_OVERRIDE for context-local Hermes home override without mutating os.environ
- Function set_hermes_home_override(path) sets the override and returns a reset token
- Imports from hermes_platform.host.runtime: _detect_container, is_container, is_termux, is_wsl

## Concepts
- shared constants
- context-local override
- ContextVar
- import-safe module

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 2 · Confidence: 1_
