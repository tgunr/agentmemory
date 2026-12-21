---
type: Search
title: Search for permanent approval patterns in Hermes agent codebase
description: search_files for allow_permanent|permanent_approval|always_approve in *.py
resource: agentmemory://observation/obs_mxuy6j0w_2cd897c43018
tags: ["permission approval", "allow_permanent", "ACP permissions", "Hermes approval semantics", "consent prompt", "search"]
timestamp: 2026-12-19T21:47:04.016848+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A code search for permanent approval patterns found 219 matches across the Hermes agent codebase, truncated at 40 results. Key files tui_gateway/server.py and acp_adapter/permissions.py implement the approval choice logic, mapping between ACP permission options and Hermes approval semantics (once/session/always/deny) gated by the allow_permanent flag.

## Facts
- Searched /home/davec/.hermes/hermes-agent for pattern "allow_permanent|permanent_approval|always_approve" in *.py files
- Total count: 219 matches, results truncated at 40
- tui_gateway/server.py lines 647-654: builds approval choices ["once", "session", "always", "deny"] conditional on allow_permanent flag
- acp_adapter/permissions.py: _OPTION_ID_TO_HERMES maps ACP option IDs to Hermes results (allow_once->once, allow_session->session, allow_always->always, deny->deny, deny_always->deny)
- acp_adapter/permissions.py: _build_permission_options() constructs PermissionOption list based on allow_permanent, allow_session, smart_denied parameters

## Concepts
- permission approval
- allow_permanent
- ACP permissions
- Hermes approval semantics
- consent prompt

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/home/davec/.hermes/hermes-agent/acp_adapter/permissions.py`

_Importance: 5 · Confidence: 1_
