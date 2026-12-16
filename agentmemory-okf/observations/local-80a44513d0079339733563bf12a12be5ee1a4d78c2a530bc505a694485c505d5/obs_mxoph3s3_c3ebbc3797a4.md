---
type: file_write
title: Create data validation script
description: Writing check_data.py to inspect JSON workspace data
resource: agentmemory://observation/obs_mxoph3s3_c3ebbc3797a4
tags: ["data validation", "JSON inspection", "workspace data", "file_write"]
timestamp: 2026-12-15T12:56:43.875022+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 4
confidence: 1
---
# Summary

The agent created a diagnostic Python script to iterate through JSON data files in the workspace. This script is intended to identify and report files containing entries in the 'badResources' field.

## Facts
- Workspace path: /Users/davec/.hermes/kanban/workspaces/t_aa4dba71
- Script scans files in {WS}/data/*.json
- Script checks for the presence of "badResources" in the "state" object
- Script outputs filename and truncated "badResources" content for any invalid entries

## Concepts
- data validation
- JSON inspection
- workspace data

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/check_data.py`

_Importance: 4 · Confidence: 1_
