---
type: file_edit
title: Patch verification script to use ARGS instead of PLIST_ENV expansion
description: Edited /tmp/hermes-verify-realrun.py via inline Python heredoc and printed the first test section
resource: agentmemory://observation/obs_muuq2c8j_bcecc8a5e371
tags: ["env -i environment isolation", "subprocess verification harness", "interpreter identity check", "Python inline file patching", "verification script", "file_edit"]
timestamp: 2026-10-05T04:00:44.656528+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The verification script /tmp/hermes-verify-realrun.py was patched to pass *ARGS to the env -i invocation instead of flattening PLIST_ENV key/value pairs, making the interpreter-identity probe use the new argument list. The script was then executed to inspect the first test section, confirming the replacement applied cleanly. This matters because the verification harness now exercises /usr/bin/env -i with the ARGS payload before invoking the venv Python interpreter.

## Facts
- Replaced `*sum(([k, v] for k, v in PLIST_ENV.items()), [])` with `*ARGS` in two code locations (two different indentation levels) inside /tmp/hermes-verify-realrun.py
- The printed section is titled "### 1. interpreter identity under env -i"
- Test runs subprocess.run(["/usr/bin/env", "-i", *ARGS, "/Users/davec/.venv/bin/python3", PROBE], capture_output=True, text=True, timeout=60)
- Test prints r.stdout.strip() or the last 800 characters of r.stderr
- Command exited with code 0; script writes the modified file and prints the slice between "### 1" and "### 2"

## Concepts
- env -i environment isolation
- subprocess verification harness
- interpreter identity check
- Python inline file patching
- verification script

## Files
- `/tmp/hermes-verify-realrun.py`

_Importance: 4 · Confidence: 1_
