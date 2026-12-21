---
type: CommandRun
title: Pytest move_to_project run failed: pytest module not found
description: Targeted gateway session-policy test command did not execute due to missing pytest
resource: agentmemory://observation/obs_mvwp32eq_3626c5dcb724
tags: ["pytest", "Python 3.14", "Hermes agent", "gateway session policy verbs", "move_to_project", "commandrun"]
timestamp: 2026-10-31T17:48:33.645462+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 2
confidence: 1
---
# Summary

A targeted pytest run for the gateway session-policy verb move_to_project was attempted in the Hermes agent repository. The Python 3.14 environment lacked pytest, so no tests ran; the pipeline still reported exit_code 0 because the output was piped through tail.

## Facts
- Command targeted tests/gateway/test_session_policy_verbs.py with -k move_to_project -q.
- Python 3.14 interpreter was invoked from the Hermes agent tools path with HERMES_HOME=/Users/davec/.hermes and a PYTHONPATH including the agent and venv site-packages.
- Output was: No module named pytest.
- Reported exit_code was 0 because output was piped through tail, masking the pytest failure.

## Concepts
- pytest
- Python 3.14
- Hermes agent
- gateway session policy verbs
- move_to_project

## Files
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_session_policy_verbs.py`

_Importance: 2 · Confidence: 1_
