---
type: CommandRun
title: Searched hermes_cli for fork/branch features
description: execute_code via post_tool_call hook
resource: agentmemory://observation/obs_munxd3zk_7bb668682677
tags: ["Git repository forking", "REST API /forks endpoint", "skills_hub.py", "commandrun"]
timestamp: 2026-09-30T09:50:41.261427+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Searched the hermes_cli codebase for fork-related functionality to understand repository forking features. Found a POST /forks API call in skills_hub.py that forks a target repository, along with many other files mentioning "fork" in various contexts. This indicates repository forking is implemented via a REST API call in the skills hub module.

## Facts
- Grep for "fork" across hermes_cli found 19 files including main_desktop.py, auth.py, skills_hub.py, config.py, relaunch.py, and others
- skills_hub.py line 1209 contains: resp = call("post", f"{target_repo}/forks", timeout=30)
- Second grep specifically matching "Fork this session", "/fork", or "fork the session" returned only the skills_hub.py forks API call
- Command completed successfully with exit code 0, duration 0.81 seconds, kernel reused session

## Concepts
- Git repository forking
- REST API /forks endpoint
- skills_hub.py

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/skills_hub.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/auth.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
