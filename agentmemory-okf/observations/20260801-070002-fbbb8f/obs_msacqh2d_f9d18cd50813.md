---
type: FileRead
title: Read session info implementation in server.py
description: Examining _session_info function logic
resource: agentmemory://observation/obs_msacqh2d_f9d18cd50813
tags: ["session management", "YOLO mode", "reasoning effort", "model switching", "fileread"]
timestamp: 2026-08-01T12:32:47.842184+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

The agent read a segment of server.py to understand how session metadata, specifically reasoning effort, YOLO mode, and model switching, is prepared for the frontend. This is crucial for understanding how state transitions and approval settings are communicated to the user.

## Facts
- The _session_info function aggregates agent and session state for UI reporting.
- Reasoning effort is determined by reasoning_config; 'none' is explicitly used when disabled to distinguish from default.
- YOLO mode (auto-approval) is calculated from _YOLO_MODE_FROZEN, session-specific settings, and global approval_mode.
- Model reporting prioritizes 'pending_model_switch' to ensure UI reflects the upcoming turn's configuration.

## Concepts
- session management
- YOLO mode
- reasoning effort
- model switching

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
