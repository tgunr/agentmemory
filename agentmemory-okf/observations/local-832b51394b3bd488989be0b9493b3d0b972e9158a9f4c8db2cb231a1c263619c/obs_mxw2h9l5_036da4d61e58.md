---
type: file_edit
title: Improved JSON extraction in model_client.py
description: opportunity_scanner/model_client.py patch applied successfully
resource: agentmemory://observation/obs_mxw2h9l5_036da4d61e58
tags: ["JSON parsing", "balanced braces", "model output extraction", "file_edit"]
timestamp: 2026-12-20T16:35:09.641783+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

Updated the model client's JSON extraction to robustly handle draft JSON in model reasoning by scanning all balanced brace candidates and returning the final valid object instead of the first regex match. This prevents parsing failures when models emit multiple JSON objects before the real answer.

## Facts
- Added _json_candidates helper that yields balanced {…} substrings, handling nesting via depth tracking
- _extract_json now tries all balanced candidates in reverse order and keeps the last valid JSON, replacing the greedy re.search(r"\{.*\}") first-match approach
- File: /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/model_client.py
- Patch status: ok, success: true, duration 142 ms

## Concepts
- JSON parsing
- balanced braces
- model output extraction

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/model_client.py`

_Importance: 5 · Confidence: 1_
