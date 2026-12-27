---
type: CommandRun
title: tui_gateway.methods_tools missing _load_cfg attribute
description: Python script fails when calling mt._load_cfg()
resource: agentmemory://observation/obs_mt38ztxk_d0084e5d2b00
tags: ["Python module import", "AttributeError", "tui_gateway.methods_tools", "_load_cfg function", "commandrun"]
timestamp: 2026-08-21T17:53:25.058221+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A Python script attempted to load configuration via mt._load_cfg() from the tui_gateway.methods_tools module, but the attribute does not exist. The module imported successfully from /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py, yet _load_cfg is missing, suggesting it may have been renamed, removed, or defined in a different module.

## Facts
- Executed python3 -c importing tui_gateway.methods_tools from /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- AttributeError: module 'tui_gateway.methods_tools' has no attribute '_load_cfg'
- _load_cfg source reported as NOT FOUND via inspect.getfile
- Command exit code was 0 despite the traceback

## Concepts
- Python module import
- AttributeError
- tui_gateway.methods_tools
- _load_cfg function

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
