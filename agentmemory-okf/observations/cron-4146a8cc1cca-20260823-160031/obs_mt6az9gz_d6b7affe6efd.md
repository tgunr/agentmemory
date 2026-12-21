---
type: CommandRun
title: AX screen capture returned empty Finder result
description: 0x0 window with no interactable elements
resource: agentmemory://observation/obs_mt6az9gz_d6b7affe6efd
tags: ["computer use", "accessibility tree capture", "screen automation", "macOS Finder", "commandrun"]
timestamp: 2026-08-23T21:12:16.302701+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_160031
importance: 2
confidence: 1
---
# Summary

A computer_use accessibility-mode screen capture was requested to inspect the current UI state, but it returned a 0x0 geometry with zero elements and only "Finder" as the app, indicating no visible window or a permissions/focus issue. This means the capture yields no usable UI information and the call likely needs to be retried after focusing a real application window.

## Facts
- Tool: computer_use, action "capture", app "screen", mode "ax", max_elements 200
- Result reported app=Finder with empty window_title
- width=0, height=0; elements=[]; total_elements=0; 0 interactable elements
- No active/focused window was detected by the accessibility capture

## Concepts
- computer use
- accessibility tree capture
- screen automation
- macOS Finder

_Importance: 2 · Confidence: 1_
