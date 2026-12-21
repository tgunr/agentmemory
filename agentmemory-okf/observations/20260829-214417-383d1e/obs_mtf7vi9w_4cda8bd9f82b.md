---
type: CommandRun
title: Hermes CLI version check reveals missing tui_gateway module
description: Ran in pyenv Python 3.13.2 at ~/.hermes
resource: agentmemory://observation/obs_mtf7vi9w_4cda8bd9f82b
tags: ["Python package discovery", "Hermes CLI", "pyenv", "ModuleNotFoundError", "commandrun"]
timestamp: 2026-08-30T02:55:17.824781+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A terminal command checked the Hermes CLI version and package location in a pyenv Python 3.13.2 environment. It confirmed Hermes v0.20.6 is installed via git at /Users/davec/.hermes/hermes-agent, but the expected submodule hermes_cli.tui_gateway.methods_tools does not exist, raising ModuleNotFoundError. The pipeline masked the real failure, so the run should be treated as failed until re-run without piping.

## Facts
- Hermes Agent v0.20.6 (2026.8.27), upstream d6a6d87c, local 73bd9b74 (+7 carried commits)
- Install directory: /Users/davec/.hermes/hermes-agent, install method: git
- Python: 3.13.2 via /Users/davec/.pyenv/versions/3.13.2/bin/python3.13
- hermes_cli package located at /Users/davec/.hermes/hermes-agent/hermes_cli
- import hermes_cli.tui_gateway.methods_tools failed with ModuleNotFoundError: No module named 'hermes_cli.tui_gateway'
- Reported exit_code 0 is misleading — it reflects the last pipe command, not the failed Python import

## Concepts
- Python package discovery
- Hermes CLI
- pyenv
- ModuleNotFoundError

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli`

_Importance: 5 · Confidence: 1_
