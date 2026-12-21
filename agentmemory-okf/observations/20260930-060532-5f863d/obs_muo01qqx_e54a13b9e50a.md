---
type: CommandRun
title: Inspect Hermes agent installation and Python environment
description: hostname Mini.local; listing agent dir, tools dir, hermes binary, and python import test
resource: agentmemory://observation/obs_muo01qqx_e54a13b9e50a
tags: ["Hermes CLI", "Python module import", "agent installation", "commandrun"]
timestamp: 2026-09-30T11:05:49.734827+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 4
confidence: 1
---
# Summary

Investigated the Hermes agent installation layout and Python environment on Mini.local. The agent lives under /Users/davec/.hermes/hermes-agent/ with a hermes_cli package and CLI entry point, but the bundled Python 3.14 cannot import hermes_cli, indicating a path or installation issue.

## Facts
- Hostname is Mini.local
- Hermes agent root is /Users/davec/.hermes/hermes-agent/
- Agent directory contains hermes_cli package, cli.py, hermes_bootstrap.py, hermes_constants.py, and hermes_agent.egg-info
- Hermes binary is at /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Bundled Python tool is /Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3
- Importing hermes_cli from that Python failed with ModuleNotFoundError: No module named 'hermes_cli'

## Concepts
- Hermes CLI
- Python module import
- agent installation

## Files
- `/Users/davec/.hermes/hermes-agent/`
- `/Users/davec/.hermes/hermes-agent/hermes_cli`
- `/Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
