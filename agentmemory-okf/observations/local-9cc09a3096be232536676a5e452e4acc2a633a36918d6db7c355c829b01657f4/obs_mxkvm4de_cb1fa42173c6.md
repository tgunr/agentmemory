---
type: Search
title: tool_search returned no lexical matches for marketplace skill queries
description: Searched for skill marketplace capabilities; found 23 available sources but zero direct matches
resource: agentmemory://observation/obs_mxkvm4de_cb1fa42173c6
tags: ["tool_search", "skill marketplace", "MCP available sources", "no lexical matches", "search"]
timestamp: 2026-12-12T20:37:30.914537+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

A tool_search was performed with two queries related to skill marketplace functionality. Both queries returned zero lexical matches, but the system provided a list of 23 connected sources with available tools. The results suggest the capability may exist under a specific service name rather than as a generic "skill marketplace" tool, and recommend retrying with a concrete service and action.

## Facts
- Tool: tool_search, status: ok, duration: 1190ms, no error
- Query "marketplace skill" returned empty matches list
- Query "skill marketplace search install" returned empty matches list
- 23 available sources listed including cloudflare (3084 tools), agentmemory (54 tools), comfyui (100 tools), redmine (90 tools)
- Hint advises retrying with service name plus concrete action or object
- tools object is empty; no direct tool matches found

## Concepts
- tool_search
- skill marketplace
- MCP available sources
- no lexical matches

_Importance: 3 · Confidence: 1_
