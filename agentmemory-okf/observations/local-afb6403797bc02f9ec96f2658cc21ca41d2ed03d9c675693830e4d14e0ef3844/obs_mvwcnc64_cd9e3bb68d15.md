---
type: Search
title: Inspect SessionInfo interface and session working directory logic
description: Searching for session data structures and gateway implementation
resource: agentmemory://observation/obs_mvwcnc64_cd9e3bb68d15
tags: ["TypeScript interface", "Session management", "TUI gateway", "session_workdir", "search"]
timestamp: 2026-10-31T12:00:24.410126+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

The user is investigating the structure of session information in the UI-TUI and how the gateway handles session working directories. This helps map the data flow between the backend session management and the frontend type definitions.

## Facts
- SessionInfo interface extends SessionLiveInfo and includes execution_epoch, execution_generation, execution_state, and pending_submissions.
- pending_submissions contains admission_id, input_id, target_session_id, target_profile_home, status, user, and outcome.
- The string "_cwd_info" was searched for in ../../tui_gateway/session_workdir.py to understand session directory management.

## Concepts
- TypeScript interface
- Session management
- TUI gateway
- session_workdir

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/types.ts`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 5 · Confidence: 1_
