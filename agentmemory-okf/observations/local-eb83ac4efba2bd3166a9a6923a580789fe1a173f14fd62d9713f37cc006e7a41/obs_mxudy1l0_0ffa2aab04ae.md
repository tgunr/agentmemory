---
type: discovery
title: Describe session_search tool schema
description: tool_describe call returning FTS5 Hermes conversation search interface
resource: agentmemory://observation/obs_mxudy1l0_0ffa2aab04ae
tags: ["tool schema introspection", "Hermes FTS5 conversation search", "session_search", "conversation lineage scrolling", "discovery"]
timestamp: 2026-12-19T12:20:35.844733+00:00
source: agentmemory
session_id: local-eb83ac4efba2bd3166a9a6923a580789fe1a173f14fd62d9713f37cc006e7a41
importance: 3
confidence: 1
---
# Summary

A tool_describe invocation retrieved the complete parameter schema and behavioral contract for session_search, the Hermes FTS5 conversation search tool. The output defines five query shapes, scrolling via message anchors, time-bounded filtering, and adaptive versus full detail modes. This establishes how the agent can recall past conversations using session links and message IDs.

## Facts
- tool_name: tool_describe; input names: ["session_search"]
- status: ok; duration_ms: 4098; task_id: dcac91ee-af53-4f9e-a5cf-9e964fb51cbf; tool_call_id: call_f7185845e9b1539e3a1847e6
- session_search supports five shapes: query discovery, session_id + around_message_id scroll, query + session_id lineage search, session_id alone whole-session read, and no-args browse recent
- Parameters include query, limit (max 10), sort (newest/oldest), detail (adaptive/full), after/before time bounds, exclude_session_ids (maxItems 20), session_id, around_message_id, window
- Results are actual DB messages with no LLM; searches conversation history only, never direct sources like URLs, files, or contacts

## Concepts
- tool schema introspection
- Hermes FTS5 conversation search
- session_search
- conversation lineage scrolling

_Importance: 3 · Confidence: 1_
