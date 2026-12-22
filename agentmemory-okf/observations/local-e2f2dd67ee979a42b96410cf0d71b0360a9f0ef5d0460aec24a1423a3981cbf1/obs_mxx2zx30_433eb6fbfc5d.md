---
type: CommandRun
title: mirror-okf.sh session export completed
description: Cron task exported 10781 sessions via HTTP paging after local scope file was missing
resource: agentmemory://observation/obs_mxx2zx30_433eb6fbfc5d
tags: ["session export", "HTTP paging fallback", "SSH tunnel", "agent memory store", "macOS 27.0", "commandrun"]
timestamp: 2026-12-21T09:37:26.076951+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 5
confidence: 1
---
# Summary

A scheduled cron task executed mirror-okf.sh, which exported agent memory sessions from a macOS host. The local scope file had been moved to PVE, so the script fell back to HTTP paging and successfully exported 10,781 sessions with 69,299 observations, 10,067 memories, and 37,311 graph nodes. An SSH tunnel was already running on the host.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Exit code: 0, status: ok, duration: 25330ms
- Session ID: proc_d9ac7b543378
- macOS 27.0 (BuildVersion 26A428) on host
- SSH tunnel already running (PID: 14220)
- Local scope file unreadable: /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin; fell back to HTTP paging
- EXPORT_OK(http): sessions=10781 observations=69299 memories=10067 graphNodes=37311
- Status: COMMITTED_LOCAL_ONLY
- Requested wait 300s clamped to configured limit of 180s

## Concepts
- session export
- HTTP paging fallback
- SSH tunnel
- agent memory store
- macOS 27.0

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin`

_Importance: 5 · Confidence: 1_
