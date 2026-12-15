---
type: FileRead
title: Read Gateway Event Handler Implementation
description: Examining event handling logic in createGatewayEventHandler.ts
resource: agentmemory://observation/obs_mrujzfca_b3cd265a682f
tags: ["event handling", "voice activity detection (VAD)", "billing step-up", "TUI state management", "gateway events", "fileread"]
timestamp: 2026-07-21T11:11:24.006719+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 4
confidence: 1
---
# Summary

The user is inspecting the gateway event handler to understand how different types of events (notifications, billing, voice, and system logs) are surfaced in the TUI. This file defines the mapping between gateway-side events and local UI state changes.

## Facts
- Handles 'notification.show' and 'notification.clear' via turnController.
- Implements 'billing.step_up.verification' by surfacing URLs and user codes for terminal billing access.
- Processes 'voice.status' to manage UI state for listening, transcribing, and idle modes.
- Processes 'voice.transcript' to handle voice mode auto-shutdown if no speech is detected (no_speech_limit).
- Processes 'gateway.stderr' and 'browser.progress' to output system messages to the TUI.

## Concepts
- event handling
- voice activity detection (VAD)
- billing step-up
- TUI state management
- gateway events

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createGatewayEventHandler.ts`

_Importance: 4 · Confidence: 1_
