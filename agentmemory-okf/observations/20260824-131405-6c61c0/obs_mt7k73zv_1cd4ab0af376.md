---
type: CommandRun
title: Typed "Terminal" via computer_use foreground keystrokes
description: Post-tool call hook; input effect unverified, fresh state verification required
resource: agentmemory://observation/obs_mt7k73zv_1cd4ab0af376
tags: ["computer_use", "foreground keystroke injection", "unverifiable input delivery", "commandrun"]
timestamp: 2026-08-24T18:18:05.177167+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

The computer_use tool invoked a type action sending the word "Terminal" via foreground keystrokes. The operation returned ok but marked the effect as unverifiable because the driver could not confirm keystroke delivery, requiring fresh state verification via screenshot. This occurred under a post_tool_call hook.

## Facts
- Tool: computer_use, action: type, text: "Terminal"
- Delivery mode: foreground, route: global_input, effect: unverifiable
- 8 characters sent with 30ms delay; driver could not confirm delivery
- Verdict decision: verify_fresh_state
- Timestamp: 2026-08-24T18:18:05.177167+00:00

## Concepts
- computer_use
- foreground keystroke injection
- unverifiable input delivery

_Importance: 3 · Confidence: 1_
