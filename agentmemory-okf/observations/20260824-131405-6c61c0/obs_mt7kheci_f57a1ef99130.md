---
type: Error
title: Failed to type text into window 92
description: Attempted to type 'hermes gateway status' via computer_use
resource: agentmemory://observation/obs_mt7kheci_f57a1ef99130
tags: ["AXWindows", "background input refusal", "window management", "error"]
timestamp: 2026-08-24T18:26:05.152532+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

An attempt to input text into a background window failed because the window is not currently accessible in the active AX space. The operation was refused to prevent incorrect input, requiring the window to be brought to the foreground first.

## Facts
- Action 'type' was refused with code 'off_space_or_ax_unresolved'
- Target window_id is 92
- Reason: Window is not in the current AXWindows (likely on another Space or surface is unresolved)
- The system recommends moving the target window to the foreground

## Concepts
- AXWindows
- background input refusal
- window management

_Importance: 3 · Confidence: 1_
