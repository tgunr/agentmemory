---
type: Search
title: Search for SSH and isolation patterns in Python files
description: Searched *.py in /Users/davec/.hermes/hermes-agent for ssh-session-token-file, ssh_owner_nonce, desktop-ssh, isolated
resource: agentmemory://observation/obs_mtf80ak8_38b7d2abe622
tags: ["search_files", "isolated sessions", "pattern matching", "search"]
timestamp: 2026-08-30T02:59:01.108937+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

A search_files operation scanned Python source files in the hermes-agent directory for SSH token-related patterns and the term "isolated". The results show extensive usage of "isolated" across the codebase referring to session isolation, user isolation, tenant isolation, and backend isolation, but no clear matches for the SSH-specific patterns were shown in the truncated output.

## Facts
- Search found 50 matches across 18+ Python files
- Matches primarily involve the keyword "isolated" (isolated sessions, isolated users, isolated tenants, isolated backends)
- No visible matches for ssh-session-token-file, ssh_owner_nonce, or desktop-ssh in the returned output
- Files with matches include hermes_state_search.py, cron/scheduler.py, hermes_state.py, gateway/session.py, tui_gateway/methods_prompt.py, tui_gateway/server.py, and others

## Concepts
- search_files
- isolated sessions
- pattern matching

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
