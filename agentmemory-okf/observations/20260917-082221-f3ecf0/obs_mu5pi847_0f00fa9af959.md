---
type: Error
title: build_court_document.py failed: NameError msg_num undefined
description: Script execution in /tmp exited with traceback at line 237
resource: agentmemory://observation/obs_mu5pi847_0f00fa9af959
tags: ["NameError", "Python string formatting", "undefined variable", "error"]
timestamp: 2026-09-17T15:50:51.795213+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The script build_court_document.py failed during execution because msg_num is referenced but never defined. The error occurs at line 237 where the variable is interpolated into an HTML string. This needs a fix to define msg_num before use.

## Facts
- Command run: cd /tmp && python3 build_court_document.py
- Script path: /private/tmp/build_court_document.py
- Failure at line 237: NameError: name 'msg_num' is not defined
- Line content references {msg_num} inside string: <strong>Total Messages:</strong> {msg_num}<br>
- Exit code reported as 0 despite traceback (error field null)

## Concepts
- NameError
- Python string formatting
- undefined variable

## Files
- `/private/tmp/build_court_document.py`

_Importance: 5 · Confidence: 1_
