---
type: CommandRun
title: mirror-okf.sh cron job timed out after 300s
description: Task cron:9dfd463ca7d0:b70a6cc05b18445bb935f9d395ebf2eb
resource: agentmemory://observation/obs_my1c6uvp_61c63cbe977b
tags: ["shell script execution", "command timeout", "agent memory store", "HTTP paging fallback", "export failure", "commandrun"]
timestamp: 2026-12-24T09:05:51.061707+00:00
source: agentmemory
session_id: local-b45cc9b0e3a7378d9e5c32a92524cd6e698835c920f2da19670e40e4c7af289a
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh script executed as a terminal command with a 300-second timeout but hit exit code 124. It could not read the sessions.bin scope file at a moved/nonexistent agent memory store path, fell back to HTTP paging, and still did not complete in time.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh with timeout=300s
- Exit code: 124 (command timed out after 300s)
- Duration: 302964ms
- Direct export failed: unreadable scope file mem%3Asessions.bin at '/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin'
- Fell back to HTTP paging but did not complete before timeout
- Task ID: cron:9dfd463ca7d0:b70a6cc05b18445bb935f9d395ebf2eb

## Concepts
- shell script execution
- command timeout
- agent memory store
- HTTP paging fallback
- export failure

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
