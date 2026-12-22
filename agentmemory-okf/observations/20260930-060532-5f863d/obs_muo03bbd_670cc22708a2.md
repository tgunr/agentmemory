---
type: Search
title: Grep extracted pin_hermes_tree_on_pythonpath implementation
description: cron/scheduler_worker_env.py lines 64-84 in hermes-agent repo
resource: agentmemory://observation/obs_muo03bbd_670cc22708a2
tags: ["PYTHONPATH manipulation", "Python path pinning", "cron worker environment configuration", "search"]
timestamp: 2026-09-30T11:07:03.047700+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 3
confidence: 1
---
# Summary

Grep command retrieved the pin_hermes_tree_on_pythonpath function from cron/scheduler_worker_env.py in the hermes-agent repository. The function configures PYTHONPATH for cron worker environments by pinning the repo root and committed dependency site-packages, with special handling for installed package layouts where repo_root is already in site-packages.

## Facts
- Function pin_hermes_tree_on_pythonpath defined at line 64 of cron/scheduler_worker_env.py
- Prepends repo_root and committed dependency's site-packages to worker_env PYTHONPATH, never os.environ
- Skipped when repo_root equals interpreter's purelib (wheel/pipx/uv-tool installs)
- Path ordering mirrors activate_dependencies' sys.path for cron worker bootstrap consistency
- Uses helpers _installed_purelib() and _committed_dependency_site_packages()

## Concepts
- PYTHONPATH manipulation
- Python path pinning
- cron worker environment configuration

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_worker_env.py`

_Importance: 3 · Confidence: 1_
