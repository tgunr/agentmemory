---
type: file_write
title: Write Python bootstrap verification script to /tmp
description: post_tool_call hook after write_file operation
resource: agentmemory://observation/obs_muupt6ah_4c7b0b45346c
tags: ["Python bootstrap verification", "subprocess interpreter detection", "venv PATH resolution", "ファイル書き込み", "file_write"]
timestamp: 2026-10-05T03:53:37.046461+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A Python verification script was written to /tmp/hermes-verify-check.py that replicates the bootstrap._python_can_run_webui_and_agent function. It tests candidate Python executables (agent venv, webui venv, plist-configured Python) by running import yaml and AIAgent import checks, reporting whether each works with and without PYTHONPATH set. The file passed linting and was verified after writing.

## Facts
- Wrote 1323 bytes to /tmp/hermes-verify-check.py (resolved to /private/tmp/hermes-verify-check.py)
- Script replicates bootstrap._python_can_run_webui_and_agent logic as a standalone file
- Directories created: true; verified: true; lint status: ok
- Script tests Python interpreters at HERMES_WEBUI_PYTHON plist path, agent venv, and webui local venv
- Checks both with PYTHONPATH set to agent dir and clean environment yaml import

## Concepts
- Python bootstrap verification
- subprocess interpreter detection
- venv PATH resolution
- ファイル書き込み

## Files
- `/private/tmp/hermes-verify-check.py`

_Importance: 5 · Confidence: 1_
