---
type: CommandRun
title: Grep project methods in methods_projects.py
description: Search for function definitions and project method registrations in Hermes agent TUI gateway
resource: agentmemory://observation/obs_mxyhasfg_127a6bf71646
tags: ["Python method registration decorator", "TUI gateway project methods", "Hermes agent", "commandrun"]
timestamp: 2026-12-22T09:05:34.060601+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal grep command enumerated function definitions and project method registrations in methods_projects.py to map the TUI gateway's project management surface. The output shows a decorator-based registration pattern (_projects_method) for project CRUD operations, plus repo discovery and project tree building logic, with register(server) as the module entry point at line 516.

## Facts
- Command searched ~/.hermes/hermes-agent/tui_gateway/methods_projects.py for def and project method patterns using grep
- Found 80 matching lines spanning line 15 to line 516
- Key project methods registered: projects.list, projects.get, projects.create, projects.archive, projects.delete, projects.set_active, projects.for_cwd
- Entry point register(server) defined at line 516
- Repo discovery functions include _repo_discovery_policy, _scan_discovered_repos_remote, reconcile_repo_discovery_policy
- Project tree utilities include _build_project_tree, _coalesced_tree_build, _finish_tree_build
- Exit code 0, duration 85ms, no error

## Concepts
- Python method registration decorator
- TUI gateway project methods
- Hermes agent

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_projects.py`

_Importance: 4 · Confidence: 1_
