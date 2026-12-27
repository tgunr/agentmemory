---
type: CommandRun
title: Searched gateway restart endpoint and router registrations
description: grep over web_server.py and gateway/*.py for restart paths and include_router calls
resource: agentmemory://observation/obs_mxyf872j_5e44c6e6a5a5
tags: ["FastAPI route registration", "include_router", "web_routers", "gateway restart endpoint", "API routing", "commandrun"]
timestamp: 2026-12-22T08:07:33.835374+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal grep located where the /api/gateway/restart endpoint is referenced and how HTTP route routers are wired into the Hermes FastAPI app. The restart path appears in a comment at web_server.py:749, while 16 include_router statements register route modules from the web_routers package, covering files, uploads, git, linear, status, cloud, actions, audio, display, and sessions.

## Facts
- Command searched for "gateway/restart|/api/gateway/restart" in web_server.py and gateway/*.py
- Found POST /api/gateway/restart referenced in comment at web_server.py:749
- Found restart loop marker persistence at gateway/restart_loop_guard.py:7
- Found restart-when-idle docstrings at gateway/run_shutdown.py:1476 and 1910
- Command searched for include_router|web_routers in web_server.py
- Found 16 include_router calls registering web_routers submodules: memory_oauth, files, report_export, uploads, desktop_plugins, git, linear, local_models, status, cloud, actions, audio, display, actions.status, sessions.list_router

## Concepts
- FastAPI route registration
- include_router
- web_routers
- gateway restart endpoint
- API routing

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_loop_guard.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_shutdown.py`

_Importance: 4 · Confidence: 1_
