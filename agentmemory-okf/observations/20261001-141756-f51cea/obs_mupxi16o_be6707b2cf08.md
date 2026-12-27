---
type: CommandRun
title: Sanity check failed: scanner input_path is str, not Path
description: Ran temporary sanity_check_tmp.py against tests/fixtures
resource: agentmemory://observation/obs_mupxi16o_be6707b2cf08
tags: ["pathlib Path", "TypeError handling", "scanner", "commandrun"]
timestamp: 2026-10-01T19:30:03.260683+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

The sanity check exposed a type-handling bug in the scanner: scan accepts a string path but calls pathlib's resolve() without converting it to a Path. This needs fixing before the scanner can process string inputs.

## Facts
- Command copied /tmp/hermes-sanity-check.py to ./sanity_check_tmp.py, ran it with .venv/bin/python, then removed the temporary file.
- Traceback occurred at sanity_check_tmp.py line 6 calling scan("tests/fixtures").
- imgtagplus/scanner.py line 47 called input_path.resolve() and raised AttributeError because input_path is a str.
- The shell command exited with status 0 because the final rm -f succeeded.

## Concepts
- pathlib Path
- TypeError handling
- scanner

## Files
- `imgtagplus/scanner.py`
- `sanity_check_tmp.py`

_Importance: 4 · Confidence: 1_
