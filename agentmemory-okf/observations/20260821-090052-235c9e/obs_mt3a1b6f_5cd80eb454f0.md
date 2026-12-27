---
type: CommandRun
title: resolve_command test fails due to missing yaml module
description: Python import test for hermes CLI command resolution
resource: agentmemory://observation/obs_mt3a1b6f_5cd80eb454f0
tags: ["Python ModuleNotFoundError", "missing dependency yaml", "hermes CLI command resolution", "commandrun"]
timestamp: 2026-08-21T18:22:33.676092+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A test of the hermes CLI resolve_command function failed because the Python yaml package is not installed. The import chain commands.py -> utils.py -> yaml breaks at import time, preventing command resolution tests for /optimize, optimize, and /route from executing. This indicates a missing runtime dependency that must be installed before CLI command resolution can be validated.

## Facts
- Command ran: python3 -c importing resolve_command from hermes_cli.commands
- Working directory: /Users/davec/.hermes/hermes-agent
- Error: ModuleNotFoundError: No module named 'yaml' in utils.py line 15
- Traceback originates in hermes_cli/commands.py line 23 importing from utils
- Exit code was 0 despite the traceback being printed

## Concepts
- Python ModuleNotFoundError
- missing dependency yaml
- hermes CLI command resolution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/utils.py`

_Importance: 5 · Confidence: 1_
