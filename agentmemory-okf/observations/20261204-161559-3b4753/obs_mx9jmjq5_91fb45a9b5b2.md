---
type: discovery
title: Tool description: session_search
description: Inspecting session_search capabilities for conversation history retrieval
resource: agentmemory://observation/obs_mx9jmjq5_91fb45a9b5b2
tags: ["FTS5", "conversation history retrieval", "session discovery", "message window scrolling", "Hermes conversations", "discovery"]
timestamp: 2026-12-04T22:16:27.485631+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 3
confidence: 1
---
# Summary

The agent queried the description of the session_search tool to understand how to retrieve and navigate past conversation history. This tool is critical for context recovery and answering questions about previous interactions.

## Facts
- session_search uses FTS5 for full-text searching of past Hermes conversations
- Supports four shapes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args)
- Discovery mode defaults to 'adaptive' detail, hydrating the top result fully
- Provides temporal sorting ('newest', 'oldest') and time bounds ('after', 'before')
- Scroll mode uses a 'window' parameter (default 5, max 20) to center messages around an anchor

## Concepts
- FTS5
- conversation history retrieval
- session discovery
- message window scrolling
- Hermes conversations

_Importance: 3 · Confidence: 1_
