---
type: CommandRun
title: Check OpenWarp and Hermes AX window state
description: No OpenWarp process found; Hermes AXResizeable read failed
resource: agentmemory://observation/obs_mucv3v8p_076c5cc56f17
tags: ["macOS Accessibility", "System Events", "AX window attributes", "process inspection", "commandrun"]
timestamp: 2026-09-22T16:02:02.855392+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The inspection attempted to enumerate windows for OpenWarp and Hermes via macOS Accessibility. OpenWarp is not running as a named process, so no window state was collected; Hermes exists but its AXResizeable attribute could not be stringified, suggesting it may be absent or unsupported. This leaves the OpenWarp window-state question unresolved.

## Facts
- Command ran remotely in /Users/davec/Work/openwarp over SSH.
- pgrep -fl "warp-oss|OpenWarp" produced no process entries.
- System Events found no process named "OpenWarp".
- Hermes process exists, but reading attribute "AXResizeable" failed because its value could not be converted to Unicode text.
- Overall command exited with code 0.

## Concepts
- macOS Accessibility
- System Events
- AX window attributes
- process inspection

_Importance: 4 · Confidence: 1_
