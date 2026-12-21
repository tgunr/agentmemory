---
type: Error
title: Terminal tool rejected notify flag on foreground command
description: sleep 30 failed because notify requires background execution
resource: agentmemory://observation/obs_mtvgui8b_48bf767e9e4f
tags: ["terminal tool usage", "background command execution", "notification flag constraints", "error"]
timestamp: 2026-09-10T11:50:46.469140+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

A foreground terminal call using the notify option was rejected by the tool's validation, because notify is only valid for background commands. The agent learned that notification callbacks require explicitly running the command with background=true.

## Facts
- Command attempted: sleep 30 with notify=true
- Error: "notify only applies to background commands (foreground results return directly). Either drop notify, or run as terminal(command=..., background=true, notify=...)."
- Fix options: omit notify, or set background=true alongside notify

## Concepts
- terminal tool usage
- background command execution
- notification flag constraints

_Importance: 2 · Confidence: 1_
