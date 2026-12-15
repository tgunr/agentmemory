---
type: CommandRun
title: Verify launchd environment sanity
description: Running hermes-verify-launchdenv.py to check virtual environment integrity
resource: agentmemory://observation/obs_muupy548_d0b7c9a3ee4c
tags: ["python virtual environment", "ModuleNotFoundError", "dependency management", "environment bootstrap", "commandrun"]
timestamp: 2026-10-05T03:57:28.805727+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 6
confidence: 1
---
# Summary

The sanity check script revealed that the required 'yaml' module is missing across all critical virtual environments (agent, webui, and plist python). This indicates a broken bootstrap or dependency installation issue in the launchd-like environment.

## Facts
- Python version detected: 3.14.7
- Environment bootstrap failed: ModuleNotFoundError: No module named 'yaml'
- Failure occurs in .venv, agent venv, and webui .venv
- Python prefix: /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64

## Concepts
- python virtual environment
- ModuleNotFoundError
- dependency management
- environment bootstrap

## Files
- `/tmp/hermes-verify-launchdenv.py`

_Importance: 6 · Confidence: 1_
