---
type: CommandRun
title: Inspect gateway error and access logs
description: Reviewing logs for MCP authentication and platform errors
resource: agentmemory://observation/obs_mt4hh1z5_ab30ef8029a4
tags: ["MCP authentication", "OAuthNonInteractiveError", "server connection failure", "hermes mcp login", "commandrun"]
timestamp: 2026-08-22T14:38:31.740584+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

The command inspected gateway logs to diagnose system issues. It revealed a pattern of parked MCP servers due to missing OAuth tokens in a non-interactive environment, alongside connection failures for the bluebubbles platform.

## Facts
- Multiple MCP servers ('stripe', 'hugging_face', 'paypal') are failing authentication due to OAuthNonInteractiveError.
- The system requires interactive login via `hermes mcp login [service]` to resolve parked states.
- The 'bluebubbles' platform is failing to reach a server at http://localhost:1234.

## Concepts
- MCP authentication
- OAuthNonInteractiveError
- server connection failure
- hermes mcp login

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_
