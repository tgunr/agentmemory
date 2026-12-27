---
type: CommandRun
title: Amazon probe script failed: missing second argument
description: Terminal command with a Chrome user-agent piped to tail; traceback shows missing argv[2].
resource: agentmemory://observation/obs_my1gsesz_856d7d9d4490
tags: ["Python CLI argument handling", "IndexError", "terminal pipeline exit codes", "browser automation probe", "commandrun"]
timestamp: 2026-12-24T11:14:35.123872+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic tried to run an Amazon browser probe using a Python virtualenv interpreter and a user-agent argument. It crashed because the script expected a second argument, and the pipe masked the real exit code. The run should be treated as failed and retried without the pipe.

## Facts
- Ran ~/.venvs/amazon-access/bin/python /tmp/amazon_probe2.py with one positional argument: a Chrome/159.0.0.0 user-agent string for macOS.
- /tmp/amazon_probe2.py raised IndexError at line 19 because sys.argv[2] was accessed but only sys.argv[1] was supplied.
- Line 19 sets headless = (sys.argv[2] != 'headed'), so a second positional argument is expected to select headed or headless mode.
- The command piped output through tail -50; reported exit_code 0 is the pipeline status, not the Python process status, and the output contains a traceback.
- Tool guidance says re-run without tail/head to get the real exit code; full output is auto-truncated and saved to a file.

## Concepts
- Python CLI argument handling
- IndexError
- terminal pipeline exit codes
- browser automation probe

## Files
- `/tmp/amazon_probe2.py`

_Importance: 3 · Confidence: 1_
