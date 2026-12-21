---
type: CommandRun
title: Python import of tui_gateway.server fails on missing dotenv module
description: Ran in venv at /Users/davec/.hermes/hermes-agent/.venv/bin/python with HERMES_HOME set
resource: agentmemory://observation/obs_mvworxq5_dd541f0cfaff
tags: ["ModuleNotFoundError", "dotenv missing dependency", "python import chain", "tui_gateway server", "pipeline exit code masking", "commandrun"]
timestamp: 2026-10-31T17:39:54.359309+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

An investigation command to verify the presence of session.cwd.set in the tui_gateway server and contracts failed because the python environment is missing the dotenv dependency. The import chain tui_gateway.server -> hermes_cli.env_loader -> dotenv breaks at the dotenv import. Because the command was piped through tail, the exit code 0 is misleading and the actual command should be treated as failed until re-run without piping.

## Facts
- Command attempted to import tui_gateway.server and check for 'session.cwd.set' in server._methods, contracts.METHODS, and contracts.CANONICAL_METHODS
- Failure occurred at /Users/davec/.hermes/hermes-agent/tui_gateway/server.py line 33 importing hermes_cli.env_loader
- Root cause: ModuleNotFoundError: No module named 'dotenv' at /Users/davec/.hermes/hermes-agent/hermes_cli/env_loader.py line 17
- Exit code reported as 0 but is from the 'tail -20' pipeline, not the Python command itself; hint instructs to re-run without pipe to get real exit code
- Full traceback was saved to a file and output was auto-truncated by the pipeline

## Concepts
- ModuleNotFoundError
- dotenv missing dependency
- python import chain
- tui_gateway server
- pipeline exit code masking

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/env_loader.py`

_Importance: 5 · Confidence: 1_
