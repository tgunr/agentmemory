---
type: Error
title: Keyboard input refused: same_pid_keyboard_ambiguity
description: Attempted to type JavaScript snippet into Hermes Desktop window
resource: agentmemory://observation/obs_mtd84yfp_1c59a609c113
tags: ["process-scoped key events", "window ambiguity", "Hermes Desktop", "delivery_mode:foreground", "error"]
timestamp: 2026-08-28T17:27:06.323290+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

An attempt to execute a JavaScript command via keyboard typing into a Hermes Desktop window was blocked by the OS/environment to prevent input ambiguity. The operation was refused because the process manages more than one window.

## Facts
- The `type` action failed because the target process (PID 71551) owns multiple top-level windows.
- System cannot guarantee which window would receive the key events, risking mutation of a sibling window.
- Error code: same_pid_keyboard_ambiguity
- Recommended resolution: Use exact element actions, the page tool, or `delivery_mode: "foreground"`.

## Concepts
- process-scoped key events
- window ambiguity
- Hermes Desktop
- delivery_mode:foreground

_Importance: 4 · Confidence: 1_
