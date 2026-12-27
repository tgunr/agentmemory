---
type: CommandRun
title: Extracted lint warnings from /tmp/check.log in hermes-agent
description: Ran sed to view lines 600-620 and 660-670 of a lint log
resource: agentmemory://observation/obs_mwgyn6xy_f3946772fb42
tags: ["Python linting (ruff, pylint)", "legacy profile setter", "bind_profile_scope", "subprocess.run check argument", "commandrun"]
timestamp: 2026-11-14T22:11:32.706323+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A terminal command extracted specific line ranges from /tmp/check.log in the hermes-agent project, revealing multiple lint warnings including unused noqa directives, subprocess.run missing check arguments, legacy profile setters, and blocking async calls. The output also suggests migrating raw scope setters to bind_profile_scope which bundles home, secrets, and terminal policy together.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Command read /tmp/check.log lines 600-620 and 660-670
- RUF100: unused noqa directive for BLE001 at gateway/session_controls.py:111
- PLW1510: subprocess.run without explicit check argument at hermes_cli/kanban_db_dispatch.py:2457
- HX016 legacy profile setter issues at gateway/delivery.py:194 and gateway/session_open.py:68
- ASYNC240 blocking path call in async def at gateway/session_controls.py:848
- HX010 advisory snapshot_shutdown_context at gateway/shutdown_forensics.py:95
- Suggested fix pattern: bind_profile_scope moves home, secrets, and terminal policy together

## Concepts
- Python linting (ruff, pylint)
- legacy profile setter
- bind_profile_scope
- subprocess.run check argument

## Files
- `/tmp/check.log`
- `gateway/session_controls.py`
- `hermes_cli/kanban_db_dispatch.py`
- `gateway/delivery.py`
- `gateway/session_open.py`
- `gateway/shutdown_forensics.py`

_Importance: 5 · Confidence: 1_
