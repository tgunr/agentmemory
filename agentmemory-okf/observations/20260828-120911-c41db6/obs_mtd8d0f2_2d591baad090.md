---
type: CommandRun
title: Background hotkey refused: Hermes window 14280 not found
description: computer_use key action cmd+alt+i on app Hermes rejected by WindowServer
resource: agentmemory://observation/obs_mtd8d0f2_2d591baad090
tags: ["background input automation", "window_not_found", "macOS WindowServer", "hotkey delivery_mode foreground", "commandrun"]
timestamp: 2026-08-28T17:33:22.138645+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A background hotkey (cmd+alt+i) targeting the Hermes app was refused because WindowServer has no record of window ID 14280, which is closed or stale. The input likely did not land, and the system recommends escalating by re-issuing via coordinate ('px') or with delivery_mode='foreground' rather than assuming Electron/Chromium behavior.

## Facts
- Tool: computer_use, action: key, app: Hermes, keys: cmd+alt+i
- Result: ok=false, effect=refused, code=window_not_found
- WindowServer has no record of window 14280 (closed or stale); pid 86364
- Verdict decision: escalate; hint recommends re-issue by coordinate ('px') or with delivery_mode='foreground'

## Concepts
- background input automation
- window_not_found
- macOS WindowServer
- hotkey delivery_mode foreground

_Importance: 4 · Confidence: 1_
