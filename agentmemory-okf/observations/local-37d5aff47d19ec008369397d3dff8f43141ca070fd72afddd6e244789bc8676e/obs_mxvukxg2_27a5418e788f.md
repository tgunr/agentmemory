---
type: Search
title: Grep search for Hermes session key references
description: Searched ~/.hermes/hermes-agent for session-key/connection strings
resource: agentmemory://observation/obs_mxvukxg2_27a5418e788f
tags: ["grep file search", "API session key", "Conversation key", "Hermes connection", "search"]
timestamp: 2026-12-20T12:54:03.596823+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

A recursive grep search identified where Hermes session key and conversation key strings are referenced across the codebase, surfacing test files, API server code, documentation, and bundled frontend assets. This helps locate all touchpoints for the X-Hermes-Session-Key authentication/conversation identity mechanism.

## Facts
- Searched for patterns "Hermes connection", "Conversation key", and "X-Hermes-Session-Key" using grep -rln
- Excluded node_modules, .build, and __pycache__ directories
- Found 20 matching files spanning evals, tests, .kilo worktrees, persistence, tests-js, and apps/desktop
- Notable files: evals/api_delegation_http_probe.py, persistence/sqlite/_schema_ddl.py, gateway/platforms/api_server.py
- Command exited with code 0 and no error

## Concepts
- grep file search
- API session key
- Conversation key
- Hermes connection

## Files
- `./evals/api_delegation_http_probe.py`
- `./tests/tools/test_connectors_mcp.py`
- `./tests/hermes_cli/test_dashboard_peer_access.py`
- `./tests/agent/test_declared_conversation_scope.py`
- `./tests/gateway/test_api_server_declared_conversation.py`
- `./tests/gateway/test_api_server.py`
- `./tests/gateway/test_responses_request_identity.py`
- `./tests/gateway/test_api_server_runs.py`
- `./tests/gateway/test_api_server_runs_hosted_room.py`
- `./tests/gateway/test_api_runs_legacy_declared_key.py`
- `./persistence/sqlite/_schema_ddl.py`
- `./.kilo/worktrees/foil-mailman/gateway/platforms/api_server.py`
- `./apps/desktop/dist-webapp/assets/projects-J6wbaF-k.js`

_Importance: 5 · Confidence: 1_
