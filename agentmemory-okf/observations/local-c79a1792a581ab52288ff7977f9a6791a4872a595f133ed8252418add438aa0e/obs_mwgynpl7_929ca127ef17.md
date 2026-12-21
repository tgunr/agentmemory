---
type: CommandRun
title: Ruff lint scan found two PLW1510 subprocess.run warnings
description: Grepped /tmp/ruff.log in the hermes-agent repo for lint violation headers
resource: agentmemory://observation/obs_mwgynpl7_929ca127ef17
tags: ["ruff linting", "PLW1510", "subprocess.run", "Python lint warnings", "commandrun"]
timestamp: 2026-11-14T22:11:56.871885+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 3
confidence: 1
---
# Summary

A grep of /tmp/ruff.log filtered for uppercase error codes and arrow lines surfaced exactly two lint violations, both the same rule in different files. This indicates the codebase has minor subprocess error-handling gaps that could be resolved by adding check=True or similar explicit argument handling.

## Facts
- Ruff rule PLW1510 flags subprocess.run calls that omit the explicit check argument.
- Warning at gateway/run.py:2911:21 in the hermes-agent repo (/Users/davec/.hermes/hermes-agent).
- Warning at hermes_cli/kanban_db_dispatch.py:2457:21.
- Command exited with code 0 and produced only these two results.

## Concepts
- ruff linting
- PLW1510
- subprocess.run
- Python lint warnings

## Files
- `/tmp/ruff.log`
- `gateway/run.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
