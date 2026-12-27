---
type: file_edit
title: Add domain signal check to opportunity detection
description: opportunity_scanner/model_client.py patch
resource: agentmemory://observation/obs_mxw2boi6_b6b6d32927f7
tags: ["opportunity scanning", "domain filtering", "signal matching", "file_edit"]
timestamp: 2026-12-20T16:30:49.038150+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A patch was applied to model_client.py that introduces a domain signal requirement to the opportunity detection logic. The is_opportunity condition now requires both has_help and has_domain while still excluding noise signals.

## Facts
- Tool: patch, status ok, duration 195ms
- Added line: has_domain = any(signal in text for signal in _DOMAIN_SIGNALS)
- Changed is_opportunity from "has_help and not has_noise" to "has_help and has_domain and not has_noise"
- File: /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/model_client.py
- Patch success: true, lint status ok

## Concepts
- opportunity scanning
- domain filtering
- signal matching

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/model_client.py`

_Importance: 5 · Confidence: 1_
