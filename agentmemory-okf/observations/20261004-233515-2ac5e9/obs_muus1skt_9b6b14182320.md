---
type: CommandRun
title: Cleaned stale agentmemory_observer pycache and verified plugins
description: Removed stale bytecode from both plugin installs and confirmed plugin activation
resource: agentmemory://observation/obs_muus1skt_9b6b14182320
tags: ["Python bytecode cache", "__pycache__", "stale .pyc artifacts", "Hermes plugin management", "plugin.yaml", "agentmemory_observer", "commandrun"]
timestamp: 2026-10-05T04:56:18.410622+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

Removed stale __pycache__ bytecode from both agentmemory_observer plugin installs after system-python py_compile may have produced artifacts. Verified that both designer and worker profiles still load the plugin as enabled 1.0.0, with only __init__.py and plugin.yaml remaining.

## Facts
- Removed __pycache__ directories under ~/.hermes/profiles/designer/plugins/agentmemory_observer and ~/.hermes/profiles/worker/plugins/agentmemory_observer.
- Post-clean listings show only __init__.py and plugin.yaml in both plugin directories.
- hermes -p designer plugins list and hermes -p worker plugins list both show agentmemory_observer enabled with version 1.0.0.
- Command exited 0; the recursive delete was flagged and auto-approved by smart approval.
- Confirmed no stale .pyc files remained from a prior system-python py_compile.

## Concepts
- Python bytecode cache
- __pycache__
- stale .pyc artifacts
- Hermes plugin management
- plugin.yaml
- agentmemory_observer

## Files
- `~/.hermes/profiles/designer/plugins/agentmemory_observer/__pycache__`
- `~/.hermes/profiles/worker/plugins/agentmemory_observer/__pycache__`

_Importance: 4 · Confidence: 1_
