---
type: Search
title: Found PROJECTS_FILE definition in config.py
description: Search in /Users/davec/hermes-webui/api/config.py for projects.json path references
resource: agentmemory://observation/obs_ms88l4s3_30d864f17cbe
tags: ["Python path construction with pathlib", "state directory configuration", "projects.json persistence", "search"]
timestamp: 2026-07-31T01:01:07.816728+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 4
confidence: 1
---
# Summary

A search was run in the hermes-webui api config module to locate where the projects.json state file path is defined. The only result is the assignment at line 90, which builds the path from a STATE_DIR variable. This confirms the projects.json location is derived dynamically from the state directory rather than hardcoded.

## Facts
- Match found at /Users/davec/hermes-webui/api/config.py line 90: PROJECTS_FILE = STATE_DIR / "projects.json"
- Search pattern included PROJECTS_FILE assignment, projects.json filename, HERMES_WEBUI_STATE_DIR.*PROJECTS, and def .*PROJECTS_FILE variants
- Only 1 match returned out of limit 20; no function definitions referencing PROJECTS_FILE were found

## Concepts
- Python path construction with pathlib
- state directory configuration
- projects.json persistence

## Files
- `/Users/davec/hermes-webui/api/config.py`

_Importance: 4 · Confidence: 1_
