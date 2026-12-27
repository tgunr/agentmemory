---
type: CommandRun
title: Background: restart hermes gateway and restore desktop
description: Delayed gateway restart followed by desktop restore, auto-approved
resource: agentmemory://observation/obs_mxmajam2_5b1d5eeae9d2
tags: ["hermes gateway restart", "desktop restore", "background process", "smart approval", "commandrun"]
timestamp: 2026-12-13T20:22:59.450076+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A background process was started to wait 75 seconds, restart the hermes gateway, then restore the hermes desktop. The command was flagged as destructive (restarts gateway, killing running agents) but auto-approved by smart approval. The process is running with notify_on_complete enabled.

## Facts
- Command ran in background: sleep 75; hermes gateway restart; sleep 5; /Users/davec/.hermes/bin/restore-hermes-desktop
- Process session_id: proc_d44bf2df7f9b, pid 62283, exit_code 0
- Command was flagged for stop/restart hermes gateway (kills running agents) and auto-approved by smart approval
- Notify on complete: true, timeout 900s

## Concepts
- hermes gateway restart
- desktop restore
- background process
- smart approval

## Files
- `/Users/davec/.hermes/bin/restore-hermes-desktop`

_Importance: 5 · Confidence: 1_
