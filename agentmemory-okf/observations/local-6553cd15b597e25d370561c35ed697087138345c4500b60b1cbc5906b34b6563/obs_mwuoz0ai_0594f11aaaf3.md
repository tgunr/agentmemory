---
type: Search
title: Search for project tree and hierarchy logic
description: Searching codebase for parent/child and project tree construction patterns
resource: agentmemory://observation/obs_mwuoz0ai_0594f11aaaf3
tags: ["project tree construction", "parent-child session lifecycle", "session hierarchy", "process isolation", "search"]
timestamp: 2026-11-24T12:49:34.266196+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 5
confidence: 1
---
# Summary

The search was performed to locate how the system handles hierarchical structures, specifically regarding project trees and parent-child session relationships. Key findings include the project tree construction method and the logic for managing session continuity between parent and child processes.

## Facts
- Found `_build_project_tree` in `methods_projects.py`
- Found logic regarding parent/child session lifecycle in `session_lifecycle.py`
- Found references to `include_children` and `exclude_sources` in `methods_projects.py`
- Identified `session_key` and `session_id` distinction in session lifecycle management

## Concepts
- project tree construction
- parent-child session lifecycle
- session hierarchy
- process isolation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_projects.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_registry.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/profile_roster_cache.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server_requests.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker_client.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_factory.py`

_Importance: 5 · Confidence: 1_
