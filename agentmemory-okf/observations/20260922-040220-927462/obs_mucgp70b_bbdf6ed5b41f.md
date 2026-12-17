---
type: CommandRun
title: List running Warp and Hermes processes
description: Checking process status for OpenWarp and Hermes agent
resource: agentmemory://observation/obs_mucgp70b_bbdf6ed5b41f
tags: ["process management", "shell environment injection", "SSH multiplexing", "hermes-agent", "commandrun"]
timestamp: 2026-09-22T09:18:43.630433+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 3
confidence: 1
---
# Summary

The user executed a piped grep command to identify processes related to "warp", "script/run", or "openwarp". The output reveals the active OpenWarp application and the background Hermes agent processes managing shell environments and SSH connections.

## Facts
- OpenWarp.app is running (PID 38912/38914)
- Hermes agent processes are active via zsh and ssh (PID 51259, 51250)
- Environment variables like AI_AGENT and HERMES_AGENT are being injected into shell sessions
- Working directory identified as /Users/davec/Work/openwarp

## Concepts
- process management
- shell environment injection
- SSH multiplexing
- hermes-agent

## Files
- `/Users/davec/Work/openwarp`

_Importance: 3 · Confidence: 1_
