---
type: Search
title: tool_search for chrome devtools returned no matches
description: Query "chrome devtools navigate_page performance_start_trace" found zero lexical matches; retry advised
resource: agentmemory://observation/obs_mx9746yb_b432e7fb84d3
tags: ["tool_search", "Chrome DevTools", "browser automation", "performance tracing", "MCP tool discovery", "tool sources", "search"]
timestamp: 2026-12-04T16:26:15.731921+00:00
source: agentmemory
session_id: 20261204_102551_bad9a3
importance: 3
confidence: 1
---
# Summary

A tool_search was issued for Chrome DevTools tools (navigate_page, performance_start_trace) as part of task sa-1-8ac15ca3, but the search returned no matches. The tool listing shows no Chrome DevTools MCP source is connected — only browser (1 tool), computer_use (1 tool), and desktop_ui (9 tools) are browser-adjacent options among 22 sources totaling 3412 tools. The returned hint advises retrying with a service name plus a concrete action/object before concluding the capability is unavailable.

## Facts
- tool_search query: "chrome devtools navigate_page performance_start_trace" returned matches: [] (no lexical matches)
- total_available tools across connected sources: 3412
- Connected sources and tool counts: cloudflare 3081, comfyui 100, redmine 90, agentmemory 54, iMCP 21, BTT 18, docmost 11, desktop_ui 9, apple-mcp 8, browser 1, computer_use 1, image_gen 1, project 1, session_search 1, terminal 1, todo 1, tts 1, video 1, video_gen 1, web-search-plus 1, x_search 1
- Hint from tool: "This query returned no lexical matches, but the sources above are connected and their tools remain available. Retry tool_search with the service name plus a concrete action or object before concluding the capability is unavailable."
- There is no dedicated "chrome devtools" source; browser and computer_use each expose only 1 tool, desktop_ui exposes 9
- Tool call duration 2055 ms, status ok, no error

## Concepts
- tool_search
- Chrome DevTools
- browser automation
- performance tracing
- MCP tool discovery
- tool sources

_Importance: 3 · Confidence: 1_
