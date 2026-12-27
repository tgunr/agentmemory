---
type: file_edit
title: Changed turboquant8 API port from 8008 to 8000 in Hermes config
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mt9uyqsc_c157adc53883
tags: ["Hermes config", "API endpoint configuration", "YAML patch edit", "file_edit"]
timestamp: 2026-08-26T08:55:02.937454+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A patch edit updated the turboquant8 API endpoint in the Hermes default profile config, changing the port from 8008 to 8000. The edit succeeded with lint passing, but a warning noted that a sibling subagent had previously modified the same file without this agent reading it first, creating a potential overwrite risk.

## Facts
- Modified turboquant8.api URL from http://127.0.0.1:8008/v1 to http://127.0.0.1:8000/v1
- File path: /Users/davec/.hermes/profiles/default/config.yaml
- Patch operation succeeded; lint status ok
- Warning: sibling subagent 20260825_145114_b2f55c previously modified the file without this agent reading it first

## Concepts
- Hermes config
- API endpoint configuration
- YAML patch edit

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
