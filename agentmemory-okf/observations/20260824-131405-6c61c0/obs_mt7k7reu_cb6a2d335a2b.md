---
type: Error
title: Foreground key press delivery failed
description: computer_use press_key with "return" key
resource: agentmemory://observation/obs_mt7k7reu_cb6a2d335a2b
tags: ["keyboard automation", "HID delivery", "foreground window focus", "computer_use", "error"]
timestamp: 2026-08-24T18:18:35.523876+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 5
confidence: 1
---
# Summary

A foreground key press ("return") via computer_use failed because the target window did not achieve focus, preventing HID delivery. The tool returned ok=false with delivery_failed code and an escalate verdict, indicating the operation could not complete and requires alternative handling.

## Facts
- Tool: computer_use with action "key", keys "return", delivery_mode "foreground"
- Result: ok=false, action="press_key", code="delivery_failed"
- Error message: exact target window did not become focused for foreground HID delivery
- Verdict decision: escalate
- Timestamp: 2026-08-24T18:18:35.523876+00:00

## Concepts
- keyboard automation
- HID delivery
- foreground window focus
- computer_use

_Importance: 5 · Confidence: 1_
