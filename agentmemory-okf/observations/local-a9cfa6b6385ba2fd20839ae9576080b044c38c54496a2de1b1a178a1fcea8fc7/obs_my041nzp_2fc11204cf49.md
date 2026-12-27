---
type: Search
title: Tool search for session_search returns 5 matching tools
description: Post-tool-call observation from tool_search invocation
resource: agentmemory://observation/obs_my041nzp_2fc11204cf49
tags: ["tool discovery", "session search", "agent memory", "mcp tools", "search"]
timestamp: 2026-12-23T12:30:05.749793+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A tool_search was executed with the query "session_search" and returned 5 matching tools from a pool of 3180. The results include the session_search plugin itself for Hermes conversation search/scrolling, a Granola MCP connector for meeting search, and three mcp-agentmemory tools for vision search, commit lookup, and memory recall. The operation completed successfully with no errors.

## Facts
- Tool name: tool_search
- Query: ["session_search"]
- Duration: 10234 ms, status: ok, no error
- Total available tools: 3180
- Matched tools: session_search (plugin), connectors__granola_mcp__SEARCH_MEETINGS (connectors/granola_mcp), mcp__agentmemory__memory_vision_search, mcp__agentmemory__memory_commit_lookup, mcp__agentmemory__memory_recall
- session_search description: Search or read past Hermes conversations (FTS5), five shapes by args
- granola_mcp_SEARCH_MEETINGS: Find user's meetings by plain-language query, keyword, participant/company, date
- memory_vision_search: Cross-modal image search via CLIP embeddings, requires AGENTMEMORY_IMAGE_EMBEDDINGS=true
- memory_commit_lookup: Look up agent sessions by git commit SHA, required param: sha
- memory_recall: Search stored memories and session observations, required param: query

## Concepts
- tool discovery
- session search
- agent memory
- mcp tools

_Importance: 3 · Confidence: 1_
