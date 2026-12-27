---
type: Search
title: Python union type annotations found across codebase
description: Searched hermes-agent for `: Type | None` pattern, found 50 matches
resource: agentmemory://observation/obs_mugbf06u_115a7588a2fd
tags: ["Python type annotations", "PEP 604 union types", "X | None syntax", "search"]
timestamp: 2026-09-25T02:01:54.868720+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

A file content search was run to find usages of Python's modern union type annotation syntax (Type | None) across the hermes-agent codebase. The search returned 50 matches spread across 13+ Python files, indicating widespread adoption of PEP 604-style optional type hints throughout the project, particularly in the acp_adapter, agent, cli, and tui_gateway modules.

## Facts
- Search pattern matched Python 3.10+ union type syntax (X | None) in type annotations
- Total count: 50 matches across multiple Python files
- Files with matches include run_agent.py, hermes_bootstrap.py, acp_adapter/commands.py, acp_adapter/permissions.py, acp_adapter/model_catalog.py, acp_adapter/content.py, acp_adapter/edit_approval.py, acp_adapter/session.py, cli.py, tui_gateway/methods_projects.py, tui_gateway/methods_session_control.py, tui_gateway/methods_tools.py, agent/relay_runtime.py
- relay_runtime.py has the most matches including parameters like cwd, profile_key, session_cwd, turn_cwd typed as str | None
- cli.py line 767 shows a union of multiple types: skills: str | list[str] | tuple[str, ...] | None

## Concepts
- Python type annotations
- PEP 604 union types
- X | None syntax

## Files
- `/Users/davec/.hermes/hermes-agent/run_agent.py`
- `/Users/davec/.hermes/hermes-agent/hermes_bootstrap.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/commands.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_projects.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/permissions.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session_control.py`
- `/Users/davec/.hermes/hermes-agent/agent/relay_runtime.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/model_catalog.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/content.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/edit_approval.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/session.py`

_Importance: 3 · Confidence: 1_
