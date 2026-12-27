---
type: Search
title: HERMES_SESSION_PLATFORM usage across gateway and UI modules
description: Searched ~/.hermes/hermes-agent for platform binding references in webui/desktop/dashboard/tui/api contexts
resource: agentmemory://observation/obs_mufcwqln_efcf3b70ac44
tags: ["HERMES_SESSION_PLATFORM environment variable", "gateway vs TUI/desktop session discrimination", "ContextVars session binding", "search"]
timestamp: 2026-09-24T09:55:55.687994+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Grep results show HERMES_SESSION_PLATFORM is used to identify API server/gateway sessions versus TUI/desktop sessions. The environment variable acts as a session-type discriminator, with api_server, webhook, and msgraph_webhook treated as gateway/chat-like sessions. This informs how different session contexts are handled across delegation, approval, and kanban tooling.

## Facts
- ./tools/async_delegation.py:521 checks get_session_env("HERMES_SESSION_PLATFORM", "") == "api_server"
- ./tools/approval_context.py:140 documents Webhook, msgraph_webhook, and api_server sessions binding HERMES_SESSION_PLATFORM like chat gateways
- ./tools/kanban_tools.py:1062 distinguishes gateway sessions (HERMES_SESSION_PLATFORM/CHAT_ID ContextVars) from TUI/desktop
- ./.kilo/worktrees/foil-mailman/tools/async_delegation.py:746 checks HERMES_SESSION_PLATFORM != "api_server"

## Concepts
- HERMES_SESSION_PLATFORM environment variable
- gateway vs TUI/desktop session discrimination
- ContextVars session binding

## Files
- `./tools/async_delegation.py`
- `./tools/approval_context.py`
- `./tools/kanban_tools.py`
- `./.kilo/worktrees/foil-mailman/tools/async_delegation.py`

_Importance: 5 · Confidence: 1_
