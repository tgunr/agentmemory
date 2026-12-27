---
type: CommandRun
title: Inspect Hermes state.db message history via SQLite
description: Queried recent and session-local-be2cb messages from /home/davec/.hermes/state.db
resource: agentmemory://observation/obs_mxyl3xun_84a0d61e2fd9
tags: ["SQLite database inspection", "Hermes state persistence", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T10:52:12.959765+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes SQLite state database, querying the messages table for recent entries and records matching session local-be2cb%. The output confirmed message persistence with assistant, tool, and user roles across timestamps. The command completed successfully in 1729ms.

## Facts
- Executed at Tue Dec 22 04:52:11 AM CST 2026
- Database: /home/davec/.hermes/state.db, table: messages
- Recent messages: assistant (0 chars), tool (181 chars), assistant (0 chars)
- Session local-be2cb messages span 04:18:48 to 04:52:11 on 12-22
- Command duration 1729ms, exit code 0, no error
- Auto-approved via user's saved 'always' approval for heredoc script execution

## Concepts
- SQLite database inspection
- Hermes state persistence
- terminal command execution

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
