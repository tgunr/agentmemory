---
type: file_edit
title: Updated turboquant API port from 8080 to 8000 in Hermes config
description: Hermes default profile config changed to point turboquant service to port 8000
resource: agentmemory://observation/obs_mta48tcl_d73e58fc029a
tags: ["configuration management", "API endpoint", "YAML config", "file_edit"]
timestamp: 2026-08-26T13:14:49.357760+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

A patch operation replaced the turboquant API endpoint port from 8080 to 8000 in the Hermes default profile configuration. This redirects the local turboquant service to a different port, likely reflecting a service restart or port reassignment. The edit succeeded with no lint errors.

## Facts
- Modified /Users/davec/.hermes/profiles/default/config.yaml
- Changed turboquant API URL from http://127.0.0.1:8080/v1 to http://127.0.0.1:8000/v1
- Edit applied in turboquant section around line 118
- Patch lint status: ok; modification succeeded

## Concepts
- configuration management
- API endpoint
- YAML config

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
