---
type: discovery
title: Email Backend Configuration Audit
description: Investigation of headless email access capabilities
resource: agentmemory://observation/obs_mtcymszy_0b7c0ee87dc0
tags: ["headless IMAP", "SMTP send-only", "himalaya email client", "apple-mcp", "cron job email triage", "discovery"]
timestamp: 2026-08-28T13:01:02.918883+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_080010
importance: 7
confidence: 1
---
# Summary

The system performed a grep-based audit of `.hermes` configuration files to determine why email triage failed. It discovered a critical gap: the available email tools are either send-only (himalaya) or require a GUI (apple-mcp), preventing headless inbox access.

## Facts
- Current account `davec@polymicro.net` in `himalaya` only has an SMTP send backend; no IMAP read backend exists.
- The user's primary inbox (iCloud/Google/neesee@mac.com) is only accessible via `apple-mcp`, which is GUI-dependent and unsuitable for headless cron runs.
- `himalaya v1.1.0` fails to list envelopes because no IMAP read backend is configured.
- `apple-mcp` was intentionally avoided to prevent hanging during headless execution.

## Concepts
- headless IMAP
- SMTP send-only
- himalaya email client
- apple-mcp
- cron job email triage

## Files
- `~/.hermes/email-triage-state.json`
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 7 · Confidence: 1_
