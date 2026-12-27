---
type: CommandRun
title: Hermes agent source files not found in venv
description: Terminal check for tui_gateway and hermes_cli package files
resource: agentmemory://observation/obs_mt38v65c_b3b4be16bc66
tags: ["Python virtual environment site-packages", "file existence check", "Hermes agent package structure", "commandrun"]
timestamp: 2026-08-21T17:49:47.612710+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal command to locate two Python source files within a Hermes agent virtual environment's site-packages directory. Neither tui_gateway/methods_tools.py nor hermes_cli/cli.py exists at the expected paths, indicating the package may be installed elsewhere or structured differently. This was a file existence verification that returned negative results.

## Facts
- Command searched for tui_gateway/methods_tools.py and hermes_cli/cli.py in /Users/davec/.hermes/hermes-agent/venv/lib/python*/site-packages/
- Neither file was found; only the echo separator "---" appeared in stdout
- Command exit code was 0 with no error output

## Concepts
- Python virtual environment site-packages
- file existence check
- Hermes agent package structure

## Files
- `/Users/davec/.hermes/hermes-agent/venv/lib/python*/site-packages/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/venv/lib/python*/site-packages/hermes_cli/cli.py`

_Importance: 2 · Confidence: 1_
