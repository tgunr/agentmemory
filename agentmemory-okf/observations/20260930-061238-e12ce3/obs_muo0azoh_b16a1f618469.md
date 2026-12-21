---
type: Search
title: Tool search for session history and Hermes sessions
description: Resolved available tools for recalling past conversations and managing Hermes sessions
resource: agentmemory://observation/obs_muo0azoh_b16a1f618469
tags: ["session_search", "FTS5 full-text search", "Hermes sessions", "session history recall", "desktop_ui", "cronjob management", "background terminal processes", "search"]
timestamp: 2026-09-30T11:13:01.216347+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 3
confidence: 1
---
# Summary

A tool search was run to find how to search past sessions and list Hermes sessions. The results surfaced the session_search tool and its four usage modes, plus descriptions of several related desktop, terminal, and cronjob tools. This gives the agent reliable ways to recall prior conversations and manage background or scheduled work.

## Facts
- session_search is a plugin tool from source plugin "session_search" that recalls past conversations using FTS5 full-text search or scrolls inside an existing session.
- session_search supports four shapes: query = discovery returning top-N matching sessions with the top result fully hydrated; session_id plus around_message_id = scroll to a window of messages around an anchor; session_id alone = read the whole session and resolve @session:<profile>/<id> links by splitting on '/'; no args = browse recent sessions.
- session_search returns actual DB messages with no LLM processing.
- The tool_search response also described process_manage (poll/wait/kill background terminal processes), drive_preview (desktop UI form interaction starting with action='elements'), focus_pane (reveal a Hermes desktop pane such as chat, files, terminal, review, or sessions), cronjob_manage (create/list/update/pause/resume/remove/run scheduled jobs), apply_layout (apply saved desktop layout presets), and read_window_below (identify the window behind Hermes).

## Concepts
- session_search
- FTS5 full-text search
- Hermes sessions
- session history recall
- desktop_ui
- cronjob management
- background terminal processes

_Importance: 3 · Confidence: 1_
