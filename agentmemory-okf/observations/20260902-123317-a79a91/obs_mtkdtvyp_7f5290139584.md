---
type: CommandRun
title: OCR batch loop fails: KeyError 'output' from terminal result
description: hermes_tools.terminal invoked via execute_code in /tmp/tt
resource: agentmemory://observation/obs_mtkdtvyp_7f5290139584
tags: ["OCR", "batch processing", "terminal command execution", "KeyError", "commandrun"]
timestamp: 2026-09-02T17:40:50.830242+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

The agent tried to batch-OCR PNG frames in /tmp/tt through hermes_tools.terminal, storing results in ocr_all.txt. The Python wrapper then crashed with KeyError: 'output' because the terminal call's return dictionary lacked the expected "output" key, so the OCR output could not be printed or inspected.

## Facts
- Bash loop OCR'd every frames/f_*.png in /tmp/tt using ./ocr, prepending filename via sed, appending to ocr_all.txt
- Python script accessed r["output"] on the terminal result, raising KeyError: 'output'
- Terminal tool returned exit_code 0, duration 21.62s, 178 bytes stdout captured
- Traceback occurred at line 15 of /private/tmp/hermes_exec_e3f848cc1bee/script.py

## Concepts
- OCR
- batch processing
- terminal command execution
- KeyError

## Files
- `/tmp/tt/ocr_all.txt`
- `/tmp/tt/frames/f_*.png`
- `/private/tmp/hermes_exec_e3f848cc1bee/script.py`

_Importance: 3 · Confidence: 1_
