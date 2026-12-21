---
type: discovery
title: tool_search finds no Google Calendar, Gmail, or weather tools
description: Cron task probed connected MCP tool sources; only false-positive Cloudflare matches returned
resource: agentmemory://observation/obs_mx670zdh_d583a330f5c2
tags: ["tool_search", "MCP tool discovery", "google calendar", "gmail", "weather forecast", "available sources", "capability discovery", "cron task", "discovery"]
timestamp: 2026-12-02T14:00:27.413319+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 5
confidence: 1
---
# Summary

A scheduled cron task searched the tool registry for Google Calendar, Gmail, and weather-forecast capabilities. The registry holds 3198 tools dominated by cloudflare (3055) and redmine (90), but none of the requested services are connected; the calendar query matched only unrelated Cloudflare billing tools as lexical false positives. This means those capabilities are unavailable and the task would need to retry with more specific wording for web-search-plus, or use a different source entirely.

## Facts
- tool_search run with queries: "google calendar list events", "gmail search mail", "weather forecast" (task_id cron:a9b330e497a5:1d186c09cfe049558af5e81fb257794a)
- Completed in 277ms, status ok, no error message
- Total available tools across all sources: 3198
- Google Calendar query returned only irrelevant Cloudflare tools: mcp__cloudflare__payPerUse_enabledDomains_list and mcp__cloudflare__billing_spendPolicies_audit_list
- Gmail and weather queries returned zero lexical matches; hint advised retrying with service name plus concrete action
- Connected sources and tool counts: cloudflare 3055, redmine 90, BTT 18, docmost 11, elevenlabs_music 8, agentmemory 7, browser 1, computer_use 1, image_gen 1, session_search 1, terminal 1, todo 1, tts 1, web-search-plus 1, x_search 1
- No Google Calendar, Gmail, or dedicated weather source appears in the connected sources list

## Concepts
- tool_search
- MCP tool discovery
- google calendar
- gmail
- weather forecast
- available sources
- capability discovery
- cron task

_Importance: 5 · Confidence: 1_
