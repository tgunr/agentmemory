---
type: Error
title: Key press failed: no active window captured
description: cmd+space hotkey attempt rejected by computer_use tool
resource: agentmemory://observation/obs_mt7kj1eu_4ca7be1c2612
tags: ["computer_use tool", "foreground key delivery", "window capture prerequisite", "escalation verdict", "error"]
timestamp: 2026-08-24T18:27:21.698365+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

The computer_use tool rejected a cmd+space key press because no active window had been captured yet. To send foreground input, the agent must first call capture() to establish the target window state.

## Facts
- Action requested: key press with keys "cmd+space" in "foreground" delivery_mode
- Tool returned ok: false with message "No active window — call capture() first."
- Verdict decision was "escalate"
- A capture() call is required before sending key input to the foreground window

## Concepts
- computer_use tool
- foreground key delivery
- window capture prerequisite
- escalation verdict

_Importance: 3 · Confidence: 1_
