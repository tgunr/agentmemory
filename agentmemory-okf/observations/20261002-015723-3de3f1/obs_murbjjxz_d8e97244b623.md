---
type: CommandRun
title: Process tree and uv cache lock investigation
description: Python terminal via hermes_tools inspected PIDs 75717 and 71383, plus uv cache file and lock holders
resource: agentmemory://observation/obs_murbjjxz_d8e97244b623
tags: ["process tree inspection", "uv cache locking", "lsof", "ps", "commandrun"]
timestamp: 2026-10-02T18:50:55.028150+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Ran terminal commands through hermes_tools to identify the parent processes of PIDs 75717 and 71383, then verified whether any processes hold real uv cache data files versus only lock files. Found two python3.1 processes actively memory-mapping uv archive .so files, while lsof shows 7 unique lock holders on ~/.cache/uv/.lock despite no uv process appearing in ps output.

## Facts
- PID 75717 (python3) has PPID 75669; grandparent is also python3
- PID 71383 (warp-oss) has PPID 1; grandparent is launchd
- Process python3.1 PID 38595 holds a real uv cache .so file: pydantic_core under /Users/davec/.cache/uv/archive-v0
- Process python3.1 PID 73344 holds multiple real uv cache .so files (wrapt, lxml, charset_normalizer, caio)
- lsof reports 7 unique holders of ~/.cache/uv/.lock while ps reports 0 processes named 'uv'
- Command completed in 13.6 seconds with exit code 0; kernel session reused, execution count 2

## Concepts
- process tree inspection
- uv cache locking
- lsof
- ps

## Files
- `/Users/davec/.cache/uv/.lock`
- `/Users/davec/.cache/uv/archive-v0/gSKJ_2k0JBpkfKd3/lib/python3.14/site-packages/pydantic_core/_pydantic_core.cpython-314-darwin.so`
- `/Users/davec/.cache/uv/archive-v0/_GMp17jGvQ8fHWEl/lib/python3.12/site-packages/wrapt/_wrappers.cpython-312-darwin.so`

_Importance: 5 · Confidence: 1_
