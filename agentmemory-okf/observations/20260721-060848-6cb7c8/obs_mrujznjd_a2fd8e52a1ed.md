---
type: FileRead
title: Read createGatewayEventHandler.ts
description: Examining event handler logic for the TUI gateway
resource: agentmemory://observation/obs_mrujznjd_a2fd8e52a1ed
tags: ["event handling", "subagent lifecycle", "TUI state management", "pattern matching", "fileread"]
timestamp: 2026-07-21T11:11:34.630537+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 5
confidence: 1
---
# Summary

The user is inspecting the event handling logic in the TUI gateway. This code maps backend events (like subagent spawning, approvals, and secret requests) to UI state updates and status messages.

## Facts
- The file handles various event types: 'clarify.request', 'approval.request', 'sudo.request', 'secret.request', 'background.complete', 'review.summary', and subagent lifecycle events.
- 'approval.request' logic includes an 'allowPermanent' option unless explicitly set to false.
- 'subagent.spawn_requested' and 'subagent.start' both trigger 'maybeNudgeAgents()' to guide the user toward the agents view.
- 'subagent.thinking' updates the subagent status via 'turnController.upsertSubagent'.

## Concepts
- event handling
- subagent lifecycle
- TUI state management
- pattern matching

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createGatewayEventHandler.ts`

_Importance: 5 · Confidence: 1_
