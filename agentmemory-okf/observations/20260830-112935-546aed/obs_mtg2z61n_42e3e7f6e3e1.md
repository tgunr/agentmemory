---
type: CommandRun
title: Searched basic_memory package for watch service config keys
description: Investigating watch enable/disable configuration in installed package and user config
resource: agentmemory://observation/obs_mtg2z61n_42e3e7f6e3e1
tags: ["watch service configuration", "basic_memory settings", "file watching", "config keys", "commandrun"]
timestamp: 2026-08-30T17:25:56.696979+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

Ran a grep and Python inspection to locate watch service enable/disable configuration keys in the basic_memory package and user config. The search revealed multiple watch-related fields (watch_status, watch_service, watch_project_reload_interval, watch_filter) across config, schemas, services, and sync modules, but no dedicated enable_watch/disable_watch toggle. The user's config.json only has watch_project_reload_interval as a watch-related key.

## Facts
- Command searched /Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory for watch-related config keys
- Found WATCH_STATUS_JSON at config.py:27 and watch_project_reload_interval at config.py:372
- Found watch_status fields in schemas/project_info.py lines 74 and 195
- Found watch_service assignment in services/initialization.py:109
- Found watch_status/watch_status_path usage in services/project_service.py lines 1187-1199
- Found watch_service references in sync/background_sync.py lines 10, 24
- Found watch_filter_roots/watch_filter in sync/watch_service.py lines 96-177
- No explicit enable_watch or disable_watch config keys were found
- User config.json at /Users/davec/.config/basic-memory/config.json contains watch-related key: ['watch_project_reload_interval']

## Concepts
- watch service configuration
- basic_memory settings
- file watching
- config keys

## Files
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/config.py`
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/schemas/project_info.py`
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/services/initialization.py`
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/services/project_service.py`
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/sync/background_sync.py`
- `/Users/davec/.local/share/uv/tools/basic-memory/lib/python3.12/site-packages/basic_memory/sync/watch_service.py`
- `/Users/davec/.config/basic-memory/config.json`

_Importance: 4 · Confidence: 1_
