---
type: discovery
title: Apple Mail MCP tool capabilities discovered
description: Described mcp__apple_mcp__mail tool interface
resource: agentmemory://observation/obs_mtk88nma_3df3aa79dc42
tags: ["Apple Mail MCP integration", "email automation", "discovery"]
timestamp: 2026-09-02T15:04:22.160295+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

The Apple Mail MCP tool exposes five operations for reading unread emails, searching, sending, and listing mailboxes/accounts. Required parameters depend on operation: search needs a term, send needs recipient/subject/body. Optional filters allow scoping by account or mailbox.

## Facts
- Tool mcp__apple_mcp__mail interacts with Apple Mail app
- Supported operations: unread, search, send, mailboxes, accounts
- Optional filters: account, mailbox, limit
- Search requires searchTerm parameter
- Send requires to, subject, body; optional cc and bcc
- account and mailbox are optional; defaults to inbox/all accounts

## Concepts
- Apple Mail MCP integration
- email automation

_Importance: 3 · Confidence: 1_
