---
type: Search
title: Tool search for session history finds session_search plugin
description: Queried tool registry for "session search history" against 3296 available tools
resource: agentmemory://observation/obs_mwxju93p_1523e7fcf39c
tags: ["tool_search / tool discovery", "session_search plugin", "FTS5 full-text search", "Hermes conversation history", "@session link resolution", "Cloudflare Zaraz config history", "search"]
timestamp: 2026-11-26T12:49:12.853597+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 4
confidence: 1
---
# Summary

Before attempting to look up prior conversation context, the agent ran a tool_search for "session search history" and discovered the plugin-provided `session_search` tool alongside several unrelated Cloudflare billing/Zaraz history endpoints. The returned description establishes the exact call signatures for searching, scrolling, reading, or browsing past Hermes sessions over FTS5, which is the key prerequisite for retrieving earlier conversation history.

## Facts
- tool_search query: "session search history"; completed in 678 ms with no errors
- 3296 tools total available in the registry
- Matched tools: session_search, mcp__cloudflare__accounts_billing_history_list, mcp__cloudflare__zaraz_history_list, mcp__cloudflare__zaraz_history_configs_get, mcp__cloudflare__zaraz_history_update
- session_search comes from plugin source "session_search" and has no required args
- session_search searches/reads past Hermes conversations via FTS5; results are raw DB messages, no LLM involved
- session_search has four usage shapes: `query` = discovery (top-N matching sessions, top result fully hydrated); `session_id` + `around_message_id` = scroll a message window; `session_id` alone = read entire session, used to resolve `@session:<profile>/<id>` links by splitting on '/'; no args = browse recent sessions
- session_search covers conversation history ONLY
- Cloudflare MCP matches cover billing history (GET /accounts/{account_id}/billing/history) and Zaraz config history endpoints for a zone (list, configs get, restore via PUT)

## Concepts
- tool_search / tool discovery
- session_search plugin
- FTS5 full-text search
- Hermes conversation history
- @session link resolution
- Cloudflare Zaraz config history

_Importance: 4 · Confidence: 1_
