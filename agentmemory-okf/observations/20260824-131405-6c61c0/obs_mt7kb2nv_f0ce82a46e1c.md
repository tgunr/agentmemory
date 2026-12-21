---
type: CommandRun
title: List open application windows
description: computer_use list_windows action
resource: agentmemory://observation/obs_mt7kb2nv_f0ce82a46e1c
tags: ["window management", "computer_use", "macOS window listing", "commandrun"]
timestamp: 2026-08-24T18:21:10.073233+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 2
confidence: 1
---
# Summary

A computer_use tool call listed all open windows on the system, revealing four active windows belonging to System Settings, Finder, and Cua Driver, with System Settings sharing window in the foreground.

## Facts
- 4 windows are currently open across 4 applications
- System Settings (pid 28610) shows a "Sharing" window at z_index 10
- Finder (pid 89376) has two windows: an untitled window at z_index 9 and a "logs" window at z_index 8
- Cua Driver (pid 96687) has an untitled window at z_index 7
- No windows are off-screen

## Concepts
- window management
- computer_use
- macOS window listing

_Importance: 2 · Confidence: 1_
