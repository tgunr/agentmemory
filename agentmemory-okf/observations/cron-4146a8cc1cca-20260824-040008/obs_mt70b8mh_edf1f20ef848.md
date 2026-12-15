---
type: Search
title: Web search for Himalaya email MCP server
description: Researching headless IMAP setup for Himalaya CLI email client
resource: agentmemory://observation/obs_mt70b8mh_edf1f20ef848
tags: ["MCP server", "IMAP/SMTP", "headless email client", "himalaya", "config.toml", "search"]
timestamp: 2026-08-24T09:01:25.478407+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260824_040008
importance: 3
confidence: 1
---
# Summary

The user searched for information on setting up a Himalaya email MCP server in a headless environment. The search results provided configuration patterns for IMAP/SMTP using Himalaya, including secure credential management via command-line password managers.

## Facts
- Himalaya is a scriptable CLI email client supporting IMAP, SMTP, Notmuch, and Sendmail.
- Configuration is typically managed via ~/.config/himalaya/config.toml.
- Headless/automated password handling can be achieved using backend.auth.cmd (e.g., 'pass show email/imap') or keyring.
- An existing MCP server for IMAP integration is 'imap-mcp-server' by nikolausm.
- Proton Mail requires Proton Bridge for IMAP/SMTP access on localhost.

## Concepts
- MCP server
- IMAP/SMTP
- headless email client
- himalaya
- config.toml

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
