---
type: CommandRun
title: Python 3.14.7 toolchain import check fails on pydantic_core
description: Verified pydantic_core availability in bundled Hermes Python 3.14.7 (darwin-arm64)
resource: agentmemory://observation/obs_mvjm8ne2_717b860676fc
tags: ["Python dependency check", "pydantic_core missing module", "pip package installation", "exit code masking via pipe", "bundled toolchain interpreter", "commandrun"]
timestamp: 2026-10-22T14:07:54.822220+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 4
confidence: 1
---
# Summary

A diagnostic run checked whether the Hermes-managed Python 3.14.7 on darwin-arm64 has the pydantic_core and openai dependencies installed. The interpreter is present and correctly reports Python 3.14.7, but pydantic_core is missing, aborting the import chain before openai could be tested. The zero exit code is an artifact of piping to `tail`, so failure detection must inspect stderr/output rather than exit status.

## Facts
- Bundled interpreter exists at /Users/davec/.hermes/tools/python-3.14.7+20250901-darwin-arm64/bin/python3
- sys.version reports "3.14.7 (main, Sep  1 2026, 14:05:28) [Clang 22.1.3 ]"
- import pydantic_core raises ModuleNotFoundError: No module named 'pydantic_core'
- openai import never executed because the script aborted at pydantic_core
- Command exited 0 only because output was piped through `tail -8`, masking the failure

## Concepts
- Python dependency check
- pydantic_core missing module
- pip package installation
- exit code masking via pipe
- bundled toolchain interpreter

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+20250901-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
