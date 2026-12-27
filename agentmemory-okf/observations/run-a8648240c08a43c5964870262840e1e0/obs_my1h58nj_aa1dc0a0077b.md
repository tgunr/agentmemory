---
type: CommandRun
title: Music app TCC and sandbox permission logs retrieved via SSH
description: Ran log show on mini.local filtering Music process for TCC, sandbox, and permission events
resource: agentmemory://observation/obs_my1h58nj_aa1dc0a0077b
tags: ["TCC (Transparency, Consent, and Control)", "macOS sandbox extensions", "XPC IPC", "Apple Music profile permissions", "ログ収集", "commandrun"]
timestamp: 2026-12-24T11:24:33.679076+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was run on mini.local to inspect Music app logs for TCC, sandbox, and permission-related events over the last 12 hours. The output shows repeated TCC authorization IPC traffic, sandbox extension handle consumption/release, and an Apple Music profile permissions network request, along with one XPC activation failure due to "Operation not permitted". This indicates the Music app is actively requesting media/library permissions and encountering at least one sandbox-related permission denial.

## Facts
- Command executed via SSH to mini.local targeting Music process logs from last 12 hours
- Music app PID 34799 made multiple TCCAccessRequest IPC calls to com.apple.tccd and com.apple.tccd.system
- Sandbox extension token handle 0 was consumed and released by JetEngine:Sandbox
- StoreGetAppleMusicProfilePermissions request was created and scheduled, contacting https://se2.itunes.apple.com/WebObjects/MZStoreElements2.woa/wa/userProfile
- One XPC listener failed to activate with error [1: Operation not permitted]
- Command completed successfully with status ok and duration 11734 ms

## Concepts
- TCC (Transparency, Consent, and Control)
- macOS sandbox extensions
- XPC IPC
- Apple Music profile permissions
- ログ収集

## Files
- `mini.local`

_Importance: 5 · Confidence: 1_
