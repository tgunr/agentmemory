---
type: Observation
title: Described session_search tool for past-conversation lookup
description: Tool schema returned for session_search; no actual search was run.
resource: agentmemory://observation/obs_mx8z2jrt_6f24b2f8d931
tags: ["session_search", "FTS5 conversation search", "Hermes session history", "observation"]
timestamp: 2026-12-04T12:41:02.105644+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 2
confidence: 1
---
# Summary

The agent invoked tool_describe for session_search and received its parameter and behavior documentation. This defines how to find, scroll into, and read past conversation context and how to resolve session links. It is relevant because the agent should inspect direct sources before concluding history lacks information.

## Facts
- session_search searches past Hermes conversations using FTS5 and returns actual database messages without LLM processing.
- It supports discovery via query, scrolling via session_id plus around_message_id, reading a whole session via session_id alone, and browsing recent sessions with no args.
- Discovery parameters include query, limit default 3 max 10, sort newest or oldest, detail adaptive or full, after and before time bounds, and exclude_session_ids to avoid repeats up to 20.
- Scroll uses a window of messages around an anchor clamped to 1 through 20, default 5, and session_id alone resolves an @session link by splitting on slash into profile and id.
- When referring a user to a session, the returned link value must be written verbatim inline so it renders as a titled link.

## Concepts
- session_search
- FTS5 conversation search
- Hermes session history

_Importance: 2 · Confidence: 1_
