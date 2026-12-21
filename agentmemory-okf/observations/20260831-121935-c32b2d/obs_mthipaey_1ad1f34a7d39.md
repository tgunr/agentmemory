---
type: Error
title: grok-classify.py crashes: 'str' object has no attribute 'get'
description: AttributeError in first_text at line 11 during message classification
resource: agentmemory://observation/obs_mthipaey_1ad1f34a7d39
tags: ["Python AttributeError", "dict.get misuse", "message classification script", "data shape mismatch", "error"]
timestamp: 2026-08-31T17:33:55.830053+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

Running the classification script /tmp/grok-classify.py failed with an AttributeError because first_text() assumes each element of `c` is a dict supporting .get("text"), but the items are plain strings. The fix is to normalize the input: handle str elements directly in first_text (or convert items to dicts) before calling classify.

## Facts
- Command run: python3 /tmp/grok-classify.py
- Traceback origin: line 53 in module-level code: `cat = classify(title, first_text(c))`
- Failure inside first_text at line 11: `t = msg.get("text") or ""`
- Error: AttributeError: 'str' object has no attribute 'get' — msg is a string, not a dict
- Script path: /tmp/grok-classify.py
- Process reported exit_code 0 in wrapper output despite traceback
- The iterable `c` appears to contain string elements rather than message dicts

## Concepts
- Python AttributeError
- dict.get misuse
- message classification script
- data shape mismatch

## Files
- `/tmp/grok-classify.py`

_Importance: 4 · Confidence: 1_
