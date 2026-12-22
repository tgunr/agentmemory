---
type: FileRead
title: Hermes Python environment diagnostic results
description: Read /tmp/hermes-why-result.json
resource: agentmemory://observation/obs_muur56rf_ae01b28750e7
tags: ["Python environment diagnostics", "PYTHONPATH", "Hermes agent", "ModuleNotFoundError", "fileread"]
timestamp: 2026-10-05T04:30:57.144295+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Read a Hermes diagnostic JSON comparing Python environment behavior across PYTHONPATH and working-directory variants. The hermes-agent path is prepended to sys_path in pythonpath-agent mode, but yaml remains unavailable in every configuration while the agent itself runs successfully.

## Facts
- Parent Python is 3.13.2 at /Users/davec/.venv/bin/python3
- Hermes test variants use Python 3.14.7 tool at /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/
- Variants tested: no-pythonpath and pythonpath-agent, each with cwd=/tmp and cwd=/Users/davec/hermes-webui
- PYTHONPATH env is /Users/davec/.hermes/hermes-agent in pythonpath-agent variants; null otherwise
- yaml module is missing (ModuleNotFoundError) in all variants
- run_agent returns OK in all variants

## Concepts
- Python environment diagnostics
- PYTHONPATH
- Hermes agent
- ModuleNotFoundError

## Files
- `/tmp/hermes-why-result.json`

_Importance: 5 · Confidence: 1_
