---
type: CommandRun
title: Inspect Hermes system logs
description: Tail and grep error/warning logs from Hermes desktop and error logs
resource: agentmemory://observation/obs_mxnm4cp7_4606efda878e
tags: ["MCP tool name limits", "slash command collision", "context length fallback", "speech-to-text configuration", "authserv-id", "commandrun"]
timestamp: 2026-12-14T18:35:03.883849+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to inspect recent errors and warnings in the Hermes logs. The logs reveal several configuration warnings regarding MCP tool name lengths, model context fallback, email security settings, command collisions, and authentication errors in GPT-Live.

## Facts
- MCP tool names exceeding 64 chars are being automatically shortened with a hash suffix.
- Model 'subquadratic/subq-savant-1.4' context length fallback triggered (256,000 tokens).
- Email adapter requires EMAIL_AUTHSERV_ID configuration for Authentication-Results trust.
- Skills 'kanban' and 'plan' have slash command collisions with core Hermes commands.
- GPT-Live is encountering AuthError for ChatGPT sign-in.
- Wake word functionality requires speech-to-text configuration via `hermes tools`.

## Concepts
- MCP tool name limits
- slash command collision
- context length fallback
- speech-to-text configuration
- authserv-id

## Files
- `/Users/davec/.hermes/logs/errors.log`
- `/Users/davec/.hermes/logs/desktop.log`

_Importance: 4 · Confidence: 1_
