---
type: CommandRun
title: Python environment inspection reveals missing yaml module
description: Ran terminal command to list Python installations and test yaml import in default python3
resource: agentmemory://observation/obs_muqlxl4g_87d165d78615
tags: ["Python environment management", "PyYAML module", "Python interpreter discovery", "commandrun"]
timestamp: 2026-10-02T06:53:59.726230+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

A terminal command inspected available Python interpreters and tested yaml availability in the default python3. The default interpreter is a Hermes-managed Python 3.14.7 build, but the yaml module is missing from it, which would prevent any YAML processing in scripts using that interpreter.

## Facts
- Default python3 resolves to Hermes-managed Python 3.14.7 at /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- Multiple Python installations found: Hermes Python 3.14.7, pyenv 3.13.2, homebrew Python, and system Python at /usr/bin/python3
- yaml module is not installed in default python3 (ModuleNotFoundError: No module named 'yaml')
- Command exit code was 0 despite the yaml import failure

## Concepts
- Python environment management
- PyYAML module
- Python interpreter discovery

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
