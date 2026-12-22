---
type: CommandRun
title: Process manage: mirror-okf.sh SSH tunnel still running after 180s wait
description: post_tool_call hook for process_manage wait action, session proc_d9ac7b543378
resource: agentmemory://observation/obs_mxx2z9po_f50c080cd1c4
tags: ["SSH tunnel process management", "agentmemory HTTP paging export fallback", "mirror-okf.sh", "commandrun"]
timestamp: 2026-12-21T09:36:55.788788+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 5
confidence: 1
---
# Summary

A process_manage wait command ran mirror-okf.sh for the full clamped 180s window. The SSH tunnel (PID 14220) remained running with 1132s uptime, so the wait timed out without completion. The script reported tunnel already running, failed direct file export due to a moved/missing agentmemory store, and fell back to HTTP paging, successfully exporting over 10k sessions and 69k observations.

## Facts
- Tool: process_manage, action: wait, requested timeout 300s clamped to 180s, actual duration 180050ms
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Process still running (PID: 14220), uptime 1132s, status: timeout
- SSH tunnel already running warning; DISPLAY: /var/run/com.apple.launchd.g7OuQNVOAZ/org.xquartz:0
- Host: macOS 27.0, BuildVersion 26A428; network interfaces include 127.51.68.120, 10.1.2.7, 192.168.88.7
- Direct export failed (unreadable scope file /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin); fell back to HTTP paging
- EXPORT_OK(http): sessions=10781, observations=69299, memories=10067, graphNodes=37311
- Task ID: cron:9dfd463ca7d0:91c2da89e5c341fdb9a332a040d4fa3a

## Concepts
- SSH tunnel process management
- agentmemory HTTP paging export fallback
- mirror-okf.sh

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin`

_Importance: 5 · Confidence: 1_
