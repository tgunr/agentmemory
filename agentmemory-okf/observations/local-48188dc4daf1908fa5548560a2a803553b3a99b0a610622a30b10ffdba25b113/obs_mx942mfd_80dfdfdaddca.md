---
type: discovery
title: Tool Description: session_search
description: Exploring capabilities of the conversation history search tool
resource: agentmemory://observation/obs_mx942mfd_80dfdfdaddca
tags: ["FTS5", "conversation history search", "session discovery", "message scrolling", "discovery"]
timestamp: 2026-12-04T15:01:03.625796+00:00
source: agentmemory
session_id: local-48188dc4daf1908fa5548560a2a803553b3a99b0a610622a30b10ffdba25b113
importance: 3
confidence: 1
---
# Summary

The agent inspected the documentation for the session_search tool to understand how to retrieve and navigate past conversation history. This tool is essential for context retrieval regarding previous tasks and decisions.

## Facts
- session_search uses FTS5 for searching past Hermes conversations
- Supports four modes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args)
- Discovery shape allows filtering by time (after/before), sorting (newest/oldest), and detail level (adaptive/full)
- Scroll shape allows centering a message window around an anchor ID
- Results are raw DB messages, not LLM-generated summaries

## Concepts
- FTS5
- conversation history search
- session discovery
- message scrolling

_Importance: 3 · Confidence: 1_
