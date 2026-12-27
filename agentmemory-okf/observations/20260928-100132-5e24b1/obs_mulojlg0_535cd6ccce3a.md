---
type: Error
title: Batch DXF classify command failed due to notify parameter type
description: Background terminal invocation rejected invalid notify value
resource: agentmemory://observation/obs_mulojlg0_535cd6ccce3a
tags: ["terminal tool validation", "boolean parameter type", "DXF batch classification", "error"]
timestamp: 2026-09-28T20:08:14.924282+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

The batch classification command targeting DXF sample files could not be started because the notify argument was passed as the string "True" rather than a boolean. The terminal tool rejected the invocation with a type validation error. No classification work was performed.

## Facts
- Command: python3 ~/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py ~/Desktop/DXF/Samples/DXF/*.dxf --outdir ~/Desktop/DXF/dxf-out --preview
- Background mode enabled with timeout 1800 seconds
- Error: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)
- notify was passed as string "True" instead of boolean true

## Concepts
- terminal tool validation
- boolean parameter type
- DXF batch classification

## Files
- `~/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 3 · Confidence: 1_
