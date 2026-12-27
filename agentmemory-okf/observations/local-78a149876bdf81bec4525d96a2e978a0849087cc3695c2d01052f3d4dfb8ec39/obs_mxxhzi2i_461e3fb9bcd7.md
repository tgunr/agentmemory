---
type: CommandRun
title: PIL ImportError causes Swift test failure
description: Terminal extracted Swift test logs showing brain process startup failure
resource: agentmemory://observation/obs_mxxhzi2i_461e3fb9bcd7
tags: ["Python PIL import error", "Pillow _imaging module", "Swift test failure", "server startup failure", "commandrun"]
timestamp: 2026-12-21T16:37:00.858418+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A terminal command extracted Swift test logs revealing that startsTheRepoBrainAndStopsIt() failed because the Python server could not start due to a PIL/Pillow ImportError (_imaging cannot be imported). The failure propagates through cli.py → server/__init__.py → server/dispatch.py → from PIL import Image. The brain process stopped, causing all test expectations to fail: out != .started, b.running is false, and BrainProcess is not listening on port 28203.

## Facts
- Test startsTheRepoBrainAndStopsIt() failed at BrainProcessTests.swift:238-240 with expectation failures
- Root cause: ImportError: cannot import name '_imaging' from 'PIL' in Python venv at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/PIL/
- Import chain: cli.py:1945 cmd_serve → server/__init__.py:26 → server/dispatch.py:10 from PIL import Image
- All three expectations failed: out != .started, b.running is false, BrainProcess not listening on port 28203
- Command exit code 0 is from pipeline tail/head, not actual test status; run should be treated as FAILED

## Concepts
- Python PIL import error
- Pillow _imaging module
- Swift test failure
- server startup failure

## Files
- `/Users/davec/Work/freefall/src/freefall/server/dispatch.py`
- `/Users/davec/Work/freefall/src/freefall/cli.py`
- `/Users/davec/Work/freefall/src/freefall/server/__init__.py`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/PIL/__init__.py`

_Importance: 5 · Confidence: 1_
