---
type: FileRead
title: Read projects_projects.py RPC implementation
description: Examination of the Projects RPC surface and registration logic
resource: agentmemory://observation/obs_mvwjivai_57273860d2d3
tags: ["JSON-RPC", "RPC surface", "Decorator pattern", "Profile scoping", "Database connection management", "fileread"]
timestamp: 2026-10-31T15:12:53.220064+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The file defines the RPC interface for managing projects in the TUI gateway. It uses decorators to bind project-specific database connections and handles error mapping for project-related operations.

## Facts
- Uses a custom @method decorator and HandlerRegistry for RPC binding.
- Implements profile-scoped project management using hermes_cli.projects_db.
- Specific JSON-RPC error codes for projects: 5061 (generic), 5062 (no project), 5063 (invalid arg).
- Uses a mutator pattern (_register_project_mutator) to automate project-related CRUD/update methods.

## Concepts
- JSON-RPC
- RPC surface
- Decorator pattern
- Profile scoping
- Database connection management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_projects.py`

_Importance: 5 · Confidence: 1_
