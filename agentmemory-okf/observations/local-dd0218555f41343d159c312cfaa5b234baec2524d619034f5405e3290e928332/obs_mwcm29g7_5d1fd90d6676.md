---
type: Search
title: Search MCP URL/transport patterns in Hermes agent source
description: Grep of ~/.hermes/hermes-agent/src for MCP URL and streamable HTTP/SSE references
resource: agentmemory://observation/obs_mwcm29g7_5d1fd90d6676
tags: ["MCP (Model Context Protocol)", "transport discovery", "grep search", "Python source inspection", "search"]
timestamp: 2026-11-11T21:08:16.082685+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 2
confidence: 1
---
# Summary

A search was performed to locate MCP URL configuration and transport implementations such as streamable HTTP, http_mcp, and SSE in the Hermes agent codebase. The absence of matches suggests these terms are not defined in the searched MCP Python files or use different naming, so further investigation of other files or naming conventions may be needed.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent with exit code 0.
- First grep for URL keys in MCP-related Python files returned no matching lines before the === separator.
- Second grep for streamable, http_mcp, or SSE patterns in src/hermes/tools/mcp*.py returned no matching lines.
- The captured tool output contained only the === separator; any ls output for src/hermes/tools was not present.

## Concepts
- MCP (Model Context Protocol)
- transport discovery
- grep search
- Python source inspection

_Importance: 2 · Confidence: 1_
