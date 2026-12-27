---
type: CommandRun
title: Inspected .venv bin directory and Python version in imgtagplus project
description: Project at /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwzah4bw_61bc9289c682
tags: ["Python virtual environment", "DXF/imgtagplus project", "commandrun"]
timestamp: 2026-11-27T18:02:35.948870+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of the project's .venv/bin directory and printed the Python version. The environment contains imgtagplus and related DXF/ML tooling, confirming Python 3.14.7 is active in this virtual environment.

## Facts
- Command: ls .venv/bin/ | head -30; .venv/bin/python --version
- Exit code 0, no error
- Python version: 3.14.7
- Visible .venv/bin entries include activate scripts, imgtagplus, fastapi, ezdxf, huggingface-cli, fonttools, numpy-config, markdown-it
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- task_id: 20261005_021022_78c10e

## Concepts
- Python virtual environment
- DXF/imgtagplus project

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/`

_Importance: 2 · Confidence: 1_
