---
type: FileRead
title: Read prompt submission logic
description: Inspecting methods_prompt.py for prompt handling details
resource: agentmemory://observation/obs_mumzvaq5_02df56f2b061
tags: ["RPC method implementation", "input sanitization", "session management", "voice context handling", "authorization enforcement", "fileread"]
timestamp: 2026-09-29T18:13:02.856843+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The user read a segment of the `methods_prompt.py` file to understand how the `prompt.submit` RPC handles incoming user input, sanitization, authorization, and session state updates.

## Facts
- The `prompt.submit` method handles user text sanitization via `sanitize_user_prompt_text`.
- It manages "hidden" display kinds to prevent client rendering of certain intents.
- The method enforces that `_turn_author` must be a `DeliveryAuthor` stamped by the gateway, not the client.
- It implements logic for session slot limits and client surface tracking (app window, HUD, live voice).
- Live-voice context is truncated to 6000 characters if the surface is `voice-live`.

## Concepts
- RPC method implementation
- input sanitization
- session management
- voice context handling
- authorization enforcement

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
