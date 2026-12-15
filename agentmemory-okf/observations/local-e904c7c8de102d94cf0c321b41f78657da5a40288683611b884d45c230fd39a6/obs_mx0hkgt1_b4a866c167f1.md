---
type: discovery
title: Tool search for calendar, gmail, and weather
description: Searching for available MCP tools across multiple sources
resource: agentmemory://observation/obs_mx0hkgt1_b4a866c167f1
tags: ["MCP tools", "lexical search", "tool discovery", "service-oriented search", "discovery"]
timestamp: 2026-11-28T14:08:55.573848+00:00
source: agentmemory
session_id: local-e904c7c8de102d94cf0c321b41f78657da5a40288683611b884d45c230fd39a6
importance: 3
confidence: 1
---
# Summary

The agent attempted to find tools for calendar, Gmail, and weather functions. While calendar queries returned Cloudflare-specific billing/domain tools, the Gmail and weather queries yielded no direct matches, suggesting the need for more specific service-based queries.

## Facts
- Query "calendar list events" matched Cloudflare-related tools: mcp__cloudflare__payPerUse_enabledDomains_list and mcp__cloudflare__billing_spendPolicies_audit_list.
- Queries for "gmail search messages" and "weather current forecast" returned no direct lexical matches.
- Available tool sources include Cloudflare (3055 tools), Redmine (90), agentmemory (54), BTT (18), and docmost (11).
- The search system provides a hint to retry with specific service names if lexical matches fail.

## Concepts
- MCP tools
- lexical search
- tool discovery
- service-oriented search

_Importance: 3 · Confidence: 1_
