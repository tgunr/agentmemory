---
type: CommandRun
title: terminal() rejects background and notify keyword arguments
description: Python code using hermes_tools.terminal failed with TypeError
resource: agentmemory://observation/obs_mtkdy0gx_fba76219311f
tags: ["hermes_tools terminal API", "keyword argument TypeError", "background process execution", "commandrun"]
timestamp: 2026-09-02T17:44:03.292141+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

An attempt to run OCR batch processing in the background using hermes_tools.terminal with background=True and notify=True failed because the terminal function does not accept those keyword arguments. The TypeError was raised immediately at call time, preventing the OCR command from executing. The caller must use a different mechanism or API to achieve background execution and completion notification.

## Facts
- Code called terminal("cd /tmp/tt && ./ocr_batch frames/f_*.png > ocr_all.txt 2> ocr_err.txt; echo DONE_RC=$?", timeout=590, background=True, notify=True)
- Error: TypeError: terminal() got an unexpected keyword argument 'background'
- The terminal function accepts timeout but not background or notify parameters
- Script executed at /private/tmp/hermes_exec_d47da315e647/script.py, line 3
- Command exited with code 0, duration 17.22 seconds, 0 tool calls made, 350 bytes captured

## Concepts
- hermes_tools terminal API
- keyword argument TypeError
- background process execution

## Files
- `/private/tmp/hermes_exec_d47da315e647/script.py`

_Importance: 4 · Confidence: 1_
