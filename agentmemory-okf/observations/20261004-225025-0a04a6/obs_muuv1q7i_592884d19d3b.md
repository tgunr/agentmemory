---
type: file_write
title: Created Python probe measuring parent and child interpreter identity
description: Wrote /private/tmp/hermes-both-probe.py to compare venv and agent venv executions and detect a runpy shim.
resource: agentmemory://observation/obs_muuv1q7i_592884d19d3b
tags: ["Python subprocess probing", "interpreter identity", "sys.executable and sys.prefix", "sys.path hashing", "runpy shim detection", "environment variables including PYTHONPATH and HERMES_HOME", "file_write"]
timestamp: 2026-10-05T06:20:14.188031+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The probe was created to resolve conflicting earlier measurements by observing both the parent process and its child in the same execution. It compares interpreter identities across different Python environments and looks for injected runpy shim behavior that could explain inconsistent argv or sys.path results.

## Facts
- Wrote a 4062-byte Python diagnostic script to /private/tmp/hermes-both-probe.py; write was verified and lint passed.
- The script writes /tmp/hermes-both-child.py, a child program that reports side, Python version, sys.executable, sys.prefix, argv, ppid, cwd, sys.path[0], and sys.path.
- It also includes a -c child variant and imports yaml and run_agent.AIAgent to test whether those imports succeed and whether a runpy shim appears.
- Cases compare /Users/davec/.venv/bin/python3 and /Users/davec/.hermes/hermes-agent/venv/bin/python3 with a base environment and an environment adding PYTHONPATH=/Users/davec/.hermes/hermes-agent.
- Parent records its own version, executable, base executable, prefix, pid, sys.path[0], and a short md5 hash of sys.path; child records analogous fields so parent and child can be compared in one run.
- The runner captures stdout and stderr, parses the last JSON line, and flags SHIM_SEEN when stderr contains runpy or sys.argv=['-c'].

## Concepts
- Python subprocess probing
- interpreter identity
- sys.executable and sys.prefix
- sys.path hashing
- runpy shim detection
- environment variables including PYTHONPATH and HERMES_HOME

## Files
- `/private/tmp/hermes-both-probe.py`
- `/tmp/hermes-both-child.py`

_Importance: 4 · Confidence: 1_
