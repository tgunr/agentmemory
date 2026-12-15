---
type: file_write
title: Create launchd environment verification script
description: Debugging environment discrepancies between shell and launchd
resource: agentmemory://observation/obs_muupxztq_f2af401f6001
tags: ["launchd environment", "python virtualenv", "environment variable isolation", "bootstrap verification", "file_write"]
timestamp: 2026-10-05T03:57:21.947614+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic script was created to verify if different Python environments can successfully import the AIAgent when running in a clean, launchd-like environment. This is intended to isolate environment-related failures during the bootstrap process.

## Facts
- Script replicates the exact environment variables defined in the ai.hermes.webui plist
- Target environment includes specific paths for HERMES_HOME and multiple virtual environments
- Tests three distinct Python interpreters: .venv, agent venv, and webui .venv
- Cleans the environment to prevent inheritance of shell-specific PYTHON or HERMES variables

## Concepts
- launchd environment
- python virtualenv
- environment variable isolation
- bootstrap verification

## Files
- `/tmp/hermes-verify-launchdenv.py`

_Importance: 5 · Confidence: 1_
