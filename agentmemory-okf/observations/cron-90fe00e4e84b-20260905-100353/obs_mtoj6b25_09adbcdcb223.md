---
type: discovery
title: Apple Mail MCP tool capabilities described
description: tool_describe revealed mcp__apple_mcp__mail operations and parameters
resource: agentmemory://observation/obs_mtoj6b25_09adbcdcb223
tags: ["Apple Mail MCP", "email automation", "tool capability discovery", "discovery"]
timestamp: 2026-09-05T15:21:33.045399+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

A tool_describe call was made for mcp__apple_mcp__mail, revealing that the Apple Mail MCP tool can read unread emails, search emails, send emails, and list mailboxes or accounts. The send operation requires recipient, subject, and body, while search requires a search term. Account and mailbox scoping are optional.

## Facts
- Tool mcp__apple_mcp__mail supports five operations: unread, search, send, mailboxes, accounts
- Read operations include unread (limit optional) and search (searchTerm required, limit optional)
- Send operation requires to, subject, and body; cc and bcc are optional
- Optional account parameter scopes operations to a specific email account; mailbox parameter optional
- Only the operation parameter is globally required

## Concepts
- Apple Mail MCP
- email automation
- tool capability discovery

## Files
- `mcp__apple_mcp__mail`

_Importance: 3 · Confidence: 1_
