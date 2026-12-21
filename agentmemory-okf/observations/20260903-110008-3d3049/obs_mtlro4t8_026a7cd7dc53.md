---
type: file_edit
title: Replace set_btt_variable with write_status_file in kilo_usage.py
description: Switch status output mechanism after printing display string
resource: agentmemory://observation/obs_mtlro4t8_026a7cd7dc53
tags: ["BetterTouchTool variable", "status file output", "kilo usage script", "file_edit"]
timestamp: 2026-09-03T16:56:03.160167+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Updated kilo_usage.py to write the display status to a status file instead of setting a BetterTouchTool variable. This changes how the Kilo usage string is propagated out of the script.

## Facts
- File: /Users/davec/.hermes/scripts/kilo_usage.py
- Change at line ~162: replaced call to set_btt_variable(display) with write_status_file(display)
- The call occurs after print(display) in the function handling usage display/model_id error fallback
- Lint status: ok, no output
- Patch applied successfully

## Concepts
- BetterTouchTool variable
- status file output
- kilo usage script

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
