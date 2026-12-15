---
type: discovery
title: Tool Discovery: session_search
description: Detailed documentation of the session_search tool capability
resource: agentmemory://observation/obs_mu5fcla4_82a938360dcf
tags: ["FTS5 full-text search", "session management", "conversation history recall", "cross-profile access", "discovery"]
timestamp: 2026-09-17T11:06:32.758237+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 5
confidence: 1
---
# Summary

The agent inspected the definition of the 'session_search' tool. This tool is critical for recalling past conversations, navigating message history, and resolving session links across different profiles.

## Facts
- The tool uses FTS5 for searching past conversation history.
- Supports four primary modes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args).
- Includes time-based bounds (after/before) and role filters (user, assistant, tool).
- Supports cross-profile reading via the 'profile' parameter for @session links.

## Concepts
- FTS5 full-text search
- session management
- conversation history recall
- cross-profile access

_Importance: 5 · Confidence: 1_
