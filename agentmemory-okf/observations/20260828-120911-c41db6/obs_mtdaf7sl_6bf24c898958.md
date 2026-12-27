---
type: CommandRun
title: Confirm Hermes Electron PIDs and clean leftover tunnels
description: post_tool_call hook terminal command
resource: agentmemory://observation/obs_mtdaf7sl_6bf24c898958
tags: ["Electron process management", "PID verification", "process cleanup", "commandrun"]
timestamp: 2026-08-28T18:31:04.242236+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to confirm the desktop Electron application PID for Hermes and clean up any leftover tunnel processes. The command identified the main Electron process (PID 45917) and several helper processes, then attempted to terminate three tunnel PIDs.

## Facts
- Hermes Electron main process running at PID 45917
- Electron helper processes running at PIDs 46073, 47622, 45921, 45920
- App path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Attempted to kill leftover tunnel PIDs 45491, 44790, 44791

## Concepts
- Electron process management
- PID verification
- process cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 4 · Confidence: 1_
