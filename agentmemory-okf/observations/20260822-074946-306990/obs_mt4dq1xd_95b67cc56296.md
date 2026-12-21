---
type: CommandRun
title: Inspected agentmemory_observer plugin files
description: Listing plugin directory contents and reading plugin.yaml to understand observation integration
resource: agentmemory://observation/obs_mt4dq1xd_95b67cc56296
tags: ["AgentMemory REST API", "plugin manifest v1", "Python plugin hook", "tool call observations", "Hermes profiles/plugins", "commandrun"]
timestamp: 2026-08-22T12:53:33.118888+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

The command inspected the agentmemory_observer plugin to determine how tool call observations are dispatched to the local AgentMemory REST API. The plugin is a Python-based manifest v1 plugin with a small __init__.py implementation and cached bytecode for Python 3.13. This establishes the integration path used by the agent for observation logging.

## Facts
- Plugin directory is /Users/davec/.hermes/profiles/default/plugins/agentmemory_observer
- plugin.yaml declares name: agentmemory_observer, version: "1.0.0", manifest_version: 1, type: python
- Description: "Automatically sends tool call observations to the local AgentMemory REST API."
- Files present: plugin.yaml (170 bytes), __init__.py (8823 bytes), __pycache__/__init__.cpython-313.pyc (12797 bytes)
- Command exited with code 0; no config files missing

## Concepts
- AgentMemory REST API
- plugin manifest v1
- Python plugin hook
- tool call observations
- Hermes profiles/plugins

## Files
- `/Users/davec/.hermes/profiles/default/plugins/agentmemory_observer/plugin.yaml`
- `/Users/davec/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py`
- `/Users/davec/.hermes/profiles/default/plugins/agentmemory_observer/__pycache__/__init__.cpython-313.pyc`

_Importance: 5 · Confidence: 1_
