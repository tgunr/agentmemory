---
type: Search
title: Found _load_server_config usage in tui.py
description: grep for imports and _load_server_config in imgtagplus/tui.py
resource: agentmemory://observation/obs_mupurxza_851fd5beff26
tags: ["Python imports", "CLI config loading", "textual TUI framework", "search"]
timestamp: 2026-10-01T18:13:46.819372+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Searched tui.py for imports and _load_server_config references. Discovered that _load_server_config is imported from imgtagplus.cli and called in two places (lines 93 and 139) within the TUI application, showing how server configuration is loaded into the textual-based UI.

## Facts
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- _load_server_config imported from imgtagplus.cli at line 37-40
- _load_server_config() called at lines 93 and 139 in tui.py
- __version__ imported from imgtagplus at line 36
- AVAILABLE_MODELS imported from imgtagplus.profiler at line 45
- Various textual framework imports on lines 15-22

## Concepts
- Python imports
- CLI config loading
- textual TUI framework

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 3 · Confidence: 1_
