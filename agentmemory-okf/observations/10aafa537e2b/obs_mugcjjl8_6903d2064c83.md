---
type: FileRead
title: Read first 30 lines of hermes_constants.py
description: Shared constants module header and home override helpers
resource: agentmemory://observation/obs_mugcjjl8_6903d2064c83
tags: ["Python constants", "context-local override", "stdlib-only module", "fileread"]
timestamp: 2026-09-25T02:33:26.247473+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

The observation captured the initial section of the shared constants module. It establishes import safety and includes context-local home override handling plus indicator style constants.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Total lines: 1352; file size: 64013 bytes; output truncated at line 30
- Module is import-safe and stdlib-only
- Imports contextlib, os, re, shutil, stat, sys, MutableMapping, ContextVar, Token, Union, Path, and host runtime helpers
- Defines INDICATOR_STYLES and DEFAULT_INDICATOR_STYLE
- Defines set_hermes_home_override for context-local HERMES_HOME override without mutating os.environ

## Concepts
- Python constants
- context-local override
- stdlib-only module

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 2 · Confidence: 1_
