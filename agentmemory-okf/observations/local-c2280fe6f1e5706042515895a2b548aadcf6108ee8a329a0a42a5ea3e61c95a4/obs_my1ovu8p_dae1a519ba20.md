---
type: Error
title: morning_brief cron run fails with ModuleNotFoundError: personal_assistant
description: Cron job invoked via Hermes venv python3 cannot locate project package
resource: agentmemory://observation/obs_my1ovu8p_dae1a519ba20
tags: ["ModuleNotFoundError", "Python venv activation", "cron job", "import path", "error"]
timestamp: 2026-12-24T15:01:12.025601+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 5
confidence: 1
---
# Summary

A cron-scheduled morning brief failed because the default python3 (a Hermes environment venv) cannot import the personal_assistant package. The provided hint indicates the project's own venv should be used instead. Additionally, the gog and gws binaries appear absent from PATH.

## Facts
- Command executed: `command -v gog; command -v gws; python3 -m personal_assistant.daily_ops.morning_brief`
- Exit code 1; `gog` and `gws` produced no output (likely not on PATH)
- Python interpreter used: /home/davec/.hermes/installs/cbda1bed912cd098/environments/0e593b31129d4e2c95388669ef0a76de/venv/bin/python3
- Error: ModuleNotFoundError: No module named 'personal_assistant'
- Hint: activate the project venv (source .venv/bin/activate) or invoke its python directly; pip install only if genuinely absent

## Concepts
- ModuleNotFoundError
- Python venv activation
- cron job
- import path

_Importance: 5 · Confidence: 1_
