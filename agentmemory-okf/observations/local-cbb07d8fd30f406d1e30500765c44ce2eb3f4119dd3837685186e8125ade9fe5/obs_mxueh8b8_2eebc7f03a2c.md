---
type: CommandRun
title: Python environment verification: pytest and tomllib availability
description: Terminal command checked Python version, venv pytest, system pytest, and tomllib
resource: agentmemory://observation/obs_mxueh8b8_2eebc7f03a2c
tags: ["Python environment", "pytest", "virtual environment", "tomllib", "commandrun"]
timestamp: 2026-12-19T12:35:31.028381+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 4
confidence: 1
---
# Summary

A terminal command verified the Python environment by checking the Python version, pytest availability in /tmp/amz-venv/bin/python and system Python, and tomllib import. Results show Python 3.14.9, pytest 9.2.0 available only in the venv, pytest missing from system Python, and tomllib working. This confirms the test runner must be invoked via the virtual environment.

## Facts
- Python 3.14.9 is installed on the system
- Virtual environment exists at /tmp/amz-venv/bin/python with pytest 9.2.0
- pytest is not installed in system Python (ModuleNotFoundError)
- tomllib is available in system Python
- Command completed successfully with exit code 0 and no error

## Concepts
- Python environment
- pytest
- virtual environment
- tomllib

## Files
- `/tmp/amz-venv/bin/python`

_Importance: 4 · Confidence: 1_
