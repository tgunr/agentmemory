---
type: discovery
title: Described MCP Apple Mail tool schema
description: Schema lookup for mcp__apple_mcp__mail via tool_describe
resource: agentmemory://observation/obs_mt69i4h7_d6577aa0ab4a
tags: ["MCP tool schema", "Apple Mail integration", "tool_describe", "email search and send", "discovery"]
timestamp: 2026-08-23T20:30:57.064247+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_153027
importance: 3
confidence: 1
---
# Summary

A tool_describe call returned the schema for the Apple Mail MCP tool, enumerating its five operations and required/optional parameters. This enables correct invocation of mail operations such as reading unread messages, searching, or sending email.

## Facts
- Tool name: mcp__apple_mcp__mail; purpose: interact with the Apple Mail app to read unread emails, search emails, and send emails.
- Required parameter: operation (enum: unread, search, send, mailboxes, accounts).
- Optional parameters: account, mailbox, limit, cc, bcc.
- search operation requires searchTerm; send operation requires to, subject, and body.
- limit applies to unread and search operations.
- If account is omitted, searches across all accounts; if mailbox is omitted, uses inbox or searches across all mailboxes.

## Concepts
- MCP tool schema
- Apple Mail integration
- tool_describe
- email search and send

_Importance: 3 · Confidence: 1_
