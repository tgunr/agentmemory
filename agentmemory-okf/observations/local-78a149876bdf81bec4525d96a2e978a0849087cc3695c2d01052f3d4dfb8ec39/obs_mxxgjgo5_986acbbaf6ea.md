---
type: CommandRun
title: Grepped freefall commands.py for action limits
description: Inspection of validation constants and limits in src/freefall/commands.py
resource: agentmemory://observation/obs_mxxgjgo5_986acbbaf6ea
tags: ["freefall automation CLI", "command validation limits", "action input constraints", "Python constants", "commandrun"]
timestamp: 2026-12-21T15:56:32.933647+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

Inspection of the freefall command implementation revealed the validation constants governing action inputs such as typing, pointing, opening, waiting, and stroke sequences. These limits are important for understanding valid command arguments and error messages in the automation CLI.

## Facts
- File: /Users/davec/Work/freefall/src/freefall/commands.py
- Defined limits: MAX_STROKES_PER_TURN = 6, MAX_STROKE_POINTS = 40, MAX_WAIT_MS = 10_000, MAX_TYPE_CHARS = 2_000, MAX_POINT_CHARS = 200, MAX_OPEN_CHARS = 200, MAX_LABEL_CHARS = 120, MAX_ELEMENT_ID = 100_000
- Validation rejects type text longer than MAX_TYPE_CHARS (lines 335-336 and 428-429); point requires 1-{MAX_POINT_CHARS} printable chars (line 430); open requires 1-{MAX_OPEN_CHARS} printable chars for app/folder/link (line 433); wait must be 0-{MAX_WAIT_MS} ms (lines 532-533); element id must be 1..MAX_ELEMENT_ID (line 310); label is truncated to MAX_LABEL_CHARS and defaults to element_name(el) (line 347); label must be printable and within MAX_LABEL_CHARS (line 295)
- Element descriptions use element_role(el) plus optional name/ancestor, truncated to ~80 chars (lines 151, 154)
- A regex at line 714 detects model names like qwen3-vl / qwen3.5 / holo-3 variants for model-specific behavior
- Command completed with exit code 0, no errors; output truncated by head -60

## Concepts
- freefall automation CLI
- command validation limits
- action input constraints
- Python constants

## Files
- `/Users/davec/Work/freefall/src/freefall/commands.py`

_Importance: 2 · Confidence: 1_
