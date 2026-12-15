---
type: discovery
title: Search for email and messaging tools
description: Querying tool registry for email communication capabilities
resource: agentmemory://observation/obs_mt6pmdcq_5fb743e3f18e
tags: ["MCP tools", "email automation", "messaging API", "discovery"]
timestamp: 2026-08-24T04:02:09.047802+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_230003
importance: 2
confidence: 1
---
# Summary

The agent searched the tool registry to find capabilities related to sending and receiving emails and messages. Identified several relevant MCP servers including apple-mcp for local mail/messages and cloudflare for email security/infrastructure.

## Facts
- Query "email message send receive" returned 405 total matches
- mcp__apple_mcp__mail allows reading unread emails, searching, and sending emails
- mcp__apple_mcp__messages allows interacting with Apple Messages (send, read, schedule)
- mcp__iMCP__contacts_search can search for contacts by email
- mcp__cloudflare__search includes email-related products like email-security and email

## Concepts
- MCP tools
- email automation
- messaging API

_Importance: 2 · Confidence: 1_
