---
type: discovery
title: Tool Discovery: session_search
description: Details on the session_search capability
resource: agentmemory://observation/obs_mujswh5v_ce7acc7912bb
tags: ["FTS5", "session discovery", "message scrolling", "multi-profile access", "discovery"]
timestamp: 2026-09-27T12:34:42.018053+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

The agent inspected the documentation for the 'session_search' tool. This tool is used to recall past conversations through discovery, scrolling, or full session reading, supporting complex temporal and profile-based queries.

## Facts
- Uses FTS5 for searching past Hermes sessions
- Supports four operational modes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args)
- Can access other profiles via the 'profile' parameter to resolve @session links
- Allows temporal bounds using 'after' and 'before' (ISO or relative durations)
- Includes role filtering for user, assistant, and tool outputs

## Concepts
- FTS5
- session discovery
- message scrolling
- multi-profile access

_Importance: 3 · Confidence: 1_
