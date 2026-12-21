---
type: discovery
title: All Python venv candidates missing PyYAML module
description: Probe of /tmp/hermes-probe-result.json shows 4 interpreter candidates all fail gate check
resource: agentmemory://observation/obs_muuqc4n2_ac3f1804abd7
tags: ["Python virtual environments", "PyYAML dependency", "ModuleNotFoundError", "Hermes agent gate", "discovery"]
timestamp: 2026-10-05T04:08:21.371078+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A probe of Python virtual environments found that all four candidate interpreters fail to load the Hermes gate script because the PyYAML package is missing from every environment, preventing agent execution. The issue spans both project-local venvs and pyenv-managed Python installations.

## Facts
- File /tmp/hermes-probe-result.json contains probe results for 4 Python virtual environment candidates
- All 4 candidates have gate_rc: 1 (failure) due to ModuleNotFoundError: No module named 'yaml'
- Candidate paths: /Users/davec/.venv/bin/python3 (3.13.2), /Users/davec/.hermes/hermes-agent/venv/bin/python3 (3.11.15), /Users/davec/hermes-webui/.venv/bin/python3 (3.11.11), /Users/davec/.pyenv/versions/3.13.2/bin/python3.13
- Runner version is 3.13.2 with executable /Users/davec/.venv/bin/python3
- The failing script /tmp/hermes-gate-src.py imports yaml on line 1

## Concepts
- Python virtual environments
- PyYAML dependency
- ModuleNotFoundError
- Hermes agent gate

## Files
- `/tmp/hermes-probe-result.json`

_Importance: 5 · Confidence: 1_
