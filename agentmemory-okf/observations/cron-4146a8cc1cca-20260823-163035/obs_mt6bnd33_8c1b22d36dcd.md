---
type: discovery
title: Apple Mail MCP tool schema: operations and parameters
description: Tool description lookup for mcp__apple_mcp__mail
resource: agentmemory://observation/obs_mt6bnd33_8c1b22d36dcd
tags: ["MCP tool schema", "Apple Mail integration", "email operations", "tool parameter validation", "tool discovery", "discovery"]
timestamp: 2026-08-23T21:31:00.734497+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_163035
importance: 2
confidence: 1
---
# Summary

The agent queried the tool registry to learn the interface for the Apple Mail MCP tool before using it. The schema shows five operations (unread, search, send, mailboxes, accounts) with per-operation required fields, enabling correct invocation of email reading, searching, and sending. This matters because the agent must supply operation-specific parameters to avoid tool errors.

## Facts
- Tool mcp__apple_mcp__mail interacts with the Apple Mail app to read unread emails, search emails, and send emails.
- Required parameter: operation, one of 'unread', 'search', 'send', 'mailboxes', or 'accounts'.
- Optional selection params: account (searches across all accounts if omitted), mailbox (defaults to inbox or searches all mailboxes if omitted), limit (for unread and search operations).
- search operation requires searchTerm.
- send operation requires to (recipient), subject, and body; cc and bcc are optional.

## Concepts
- MCP tool schema
- Apple Mail integration
- email operations
- tool parameter validation
- tool discovery

_Importance: 2 · Confidence: 1_
