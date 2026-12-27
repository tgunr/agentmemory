---
type: CommandRun
title: SQLite query of Hermes state.db for YouTube-related messages
description: execute_code via terminal tool
resource: agentmemory://observation/obs_mxymcv21_00f53e433df8
tags: ["SQLite database query", "Hermes agent state", "YouTube credentials", "メッセージ履歴検索", "commandrun"]
timestamp: 2026-12-22T11:27:08.857703+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A Python script queried the Hermes agent's SQLite state database to find recent messages mentioning YouTube. The results show a session about adding YouTube credentials, with tool-role messages containing shell commands for checking config files, environment variables, and source code references to API keys. This was a read-only diagnostic inspection of agent state history.

## Facts
- Tool: execute_code, wrapper: terminal, duration: 4229ms, status: ok, no error
- Database path: /home/davec/.hermes/state.db
- SQL query joined messages m with sessions s, filtered m.content LIKE '%youtube%' COLLATE NOCASE, ordered by m.id DESC, LIMIT 25
- Selected columns: session_id, session title, role, first 300 chars of content (newlines replaced, truncated to 250 chars for display)
- All returned rows share session title "How do I add my credentials for youtube so…" and role "tool"
- Output includes shell commands grepping for YOUTUBE, SPOTIFY, GOOGLE_API_KEY, API_KEYS in ~/.hermes/hermes-agent config and source files
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a; tool_call_id: call_a1d1a9a169665373cd748b0d

## Concepts
- SQLite database query
- Hermes agent state
- YouTube credentials
- メッセージ履歴検索

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
