---
type: Error
title: Email policy AttributeError in triage verification script
description: Terminal command exited 1 while running /tmp/hermes-verify-triage-read2.py
resource: agentmemory://observation/obs_mx7g6eiq_d165e1c79468
tags: ["Python email package", "AttributeError", "traceback debugging", "terminal script execution", "error"]
timestamp: 2026-12-03T11:04:23.042704+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

Running the triage verification script failed during email parsing because the Python email module lacked the expected policy attribute. The failure occurred after a section labeled neesee with 8 items, preventing the verification from completing.

## Facts
- Tool: terminal; command: python3 /tmp/hermes-verify-triage-read2.py 2>&1; timeout parameter: 300; duration_ms: 1358.
- Exit status was error with exit_code 1.
- Output began with "===== neesee (8) =====" followed by a Python traceback.
- At /tmp/hermes-verify-triage-read2.py line 77, module code called get_msg(r["rowid"]).
- At line 37 inside get_msg, code called email.message_from_string(msg_text, policy=email.policy.default).
- Python raised AttributeError: module 'email' has no attribute 'policy'.

## Concepts
- Python email package
- AttributeError
- traceback debugging
- terminal script execution

## Files
- `/tmp/hermes-verify-triage-read2.py`

_Importance: 3 · Confidence: 1_
